---
layout: post
title: "[모듈 정리] GitHub Actions로 자동 배포하기 — 이론, 개념, 용어, 실습 한 번에 보기"
date: 2026-12-10 00:00:02 +0900
categories: [일지]
tags: [정리, 클라우드, 배포, CICD, 보안]
---

> 범위: AI 서비스 인 프로덕션 4번 노드 "GitHub Actions로 자동 배포하기" (1강 들어가며 ~ 8강 정리와 회고)
>
> 실습 대상: AI 친구 에이전트 서비스(`friend-agent`, Cloud Run `us-central1`), 내 GitHub 공개 저장소
>
> 그날 일지: [12/2 — CI/CD와 GitHub Actions 첫 워크플로, WIF로 키 없이 배포 준비하기]({{ site.baseurl }}{% post_url 2026-12-02-day-53 %}) · 앞 노드: [Google Cloud에 처음 배포하기 정리]({{ site.baseurl }}{% post_url 2026-12-10-gcp-first-deploy %}) · 모듈 전체: [AI 서비스 인 프로덕션 모듈 총정리]({{ site.baseurl }}{% post_url 2026-12-10-production-summary %})

## 들어가며

12/2 일지는 CI/CD 개념, `hello` 워크플로, WIF 구조까지를 적었다. 이번 글은 교안을 처음부터 다시 읽고, 일지에서 빠진 **배포 워크플로, 배포 결과 확인, 잘못된 머지 되돌리기**까지 포함해 이 노드 하나를 **이론 → 개념 → 용어 → 실습** 순서로 다시 정리했다.

1. **1부 이론**: 수동 배포의 문제, CI와 CD, 워크플로의 구조, 키 없이 배포 권한을 주는 WIF, 자동 배포가 막는 것과 못 막는 것.
2. **2부 핵심 개념 정리**
3. **3부 용어 정리**
4. **4부 실습 정리**: 순서대로 다시 따라 할 수 있게 적었다.
5. **5부 복습 질문과 남은 빈칸**

### 이 노드가 푸는 문제

에이전트 서비스는 Cloud Run 서비스 URL에서 돌고, 키는 Secret Manager의 `llm-api-key`로 읽는다. 하지만 **고칠 때마다 누군가 자기 컴퓨터에서 배포 명령을 쳐야 한다.**

- 명령을 친 사람만 무엇이 언제 배포됐는지 안다.
- 로컬에 남아 있던 고치다 만 파일이 같이 올라가도 아무도 모른다.

Vercel처럼 "저장소에 올리면 저절로 배포"되게 만들면 두 가지 질문이 생긴다.

1. **GitHub에서 도는 프로그램이 내 Google Cloud 프로젝트에 배포할 권한을 어떻게 얻는가?**
2. **머지하면 바로 사용자에게 나가는 구조에서, 잘못된 코드가 머지되면 무슨 일이 생기는가?**

이 노드의 도착점은 **PR을 머지하면 GitHub Actions가 Cloud Run에 배포하고, 그 권한은 키 파일 없이 WIF로 내 저장소 하나와 필요한 역할로 좁혀 두는 것**이다. 배포 결과는 실행 로그, 리비전, `/version`으로 확인하고, 잘못된 머지는 Revert PR로 되돌린다.

---

{% raw %}

# 1부. 이론

## 1. 수동 배포 vs CI/CD

| 구분 | 수동 배포 (지금) | CI/CD (오늘 만드는 것) |
|---|---|---|
| 흐름 | 로컬에서 수정 → 테스트(기억나면) → 로컬에서 배포 명령 | 브랜치에서 수정 → PR → CI 테스트 → 머지 → 자동 배포 |
| 기록 | 배포한 사람만 안다 | PR, 커밋, 워크플로 실행 로그에 남는다 |
| 배포 대상 | 로컬의 고치다 만 파일이 섞일 수 있다 | **저장소에 커밋된 코드만** 배포된다 |
| 테스트 | 건너뛰어도 막는 장치가 없다 | PR마다 같은 테스트가 돈다 |
| 가용성 | 그 사람 컴퓨터가 꺼져 있으면 배포 못 한다 | 배포 방법이 파일에 적혀 있어 누가 머지해도 같다 |

대가도 있다. **잘못된 코드도 머지하면 그대로 나간다.** 그래서 CI 테스트가 함께 필요하다. 이 노드는 CD를 먼저 만들고, CI 테스트는 5번 노드에서 붙인다.

## 2. CI와 CD

### CI (Continuous Integration, 지속적 통합)

- **통합**은 여러 변경을 `main` 하나로 합치는 일이다.
- 오래 모았다가 한 번에 합치면 무엇 때문에 깨졌는지 찾기 어려울 만큼 문제가 커져 있다. 그래서 **작게 나눠 자주 합치고, 합치기 전마다 같은 테스트를 자동으로 돌려** 문제를 작을 때 찾는다.
- 사람이 기억해서 돌리는 테스트는 바쁠 때 빠진다. PR마다 GitHub이 돌리게 하면 빠질 일이 없다.
- PR 화면에 표시되는 CI 결과를 **상태 체크(status check)**라고 한다.

### CD는 두 가지 뜻으로 쓰인다

| | 지속적 전달 (Continuous Delivery) | 지속적 배포 (Continuous Deployment) |
|---|---|---|
| main에 합쳐지면 | 언제든 배포할 수 있는 상태까지 만든다 | 바로 사용자에게 나간다 |
| 실제 배포 결정 | 사람이 버튼을 눌러서 | 사람의 결정 없이 |
| 이 과정에서 | 5번 노드(승인 단계) | **이번 노드** |

핵심은 **배포 방법이 사람의 손이 아니라 저장소의 파일에 적혀 있다**는 점이다. 누가 머지하든 같은 순서로 배포되고, 커밋된 코드만 나가고, 언제 어떤 커밋이 나갔는지 남는다. 문제가 생겼을 때 되돌릴 커밋을 찾을 수 있는 것도 이 기록 덕분이다.

### AI 서비스에 CI/CD가 더 필요한 이유

AI 서비스는 코드보다 작은 변경이 자주 일어난다. **지시문 한 줄, 모델 이름, 도구 설명, 확신도 기준** 같은 값이 바뀌면 답이 달라지는데, 화면만 봐서는 무엇이 바뀌었는지 알아차리기 어렵다. 그래서 "언제 어떤 변경이 나갔는가"를 남기는 일이 일반 웹 서비스보다 더 중요하고, 이상한 답이 나오면 그 시점의 변경을 찾아 되돌릴 수 있어야 한다.

## 3. GitHub Actions와 워크플로의 구조

Vercel은 CI와 CD를 안에서 대신 해 줬다. Cloud Run에는 그런 연결이 기본으로 없어서, 배포를 대신 실행해 줄 곳이 필요하다. 이 과정은 **GitHub Actions**를 쓴다.

- 저장소에 어떤 일(main에 커밋, PR 열림, 정해진 시각, 실행 버튼)이 생기면, 미리 정해 둔 명령을 **GitHub의 컴퓨터**에서 실행한다.
- 명령과 순서는 `.github/workflows/` 폴더에 YAML 파일로 적는다. 이 파일이 **워크플로**다.

### 워크플로 파일 읽는 법

| 말 | 가리키는 것 | 파일에서 |
|---|---|---|
| 워크플로 | 실행할 일 전체를 적은 파일 하나 | `.github/workflows/deploy.yml` |
| 트리거 | **언제**: 워크플로를 시작하는 이벤트 | `on:` |
| 작업 (job) | 같은 컴퓨터에서 이어서 실행되는 단계 묶음 | `jobs:` 아래 이름 |
| 단계 (step) | 작업 안에서 위에서 아래로 실행되는 일 | `steps:` 아래 항목 |
| 러너 | **어디서**: 작업을 실행하는 컴퓨터. 실행마다 새로 준비되고 끝나면 지워진다 | `runs-on: ubuntu-latest` |
| 액션 | 남이 만들어 공개한 단계 묶음 | `uses: google-github-actions/deploy-cloudrun@v3` |
| 변수와 시크릿 | 워크플로가 읽는 값. 저장소 설정에 넣는다 | `${{ vars.GCP_PROJECT_ID }}` |
| 워크플로 실행 | 한 번 돈 기록과 단계별 로그 | Actions 탭 |

- 액션 이름 뒤 `@v3`는 **버전**이다. 버전에 따라 받는 값과 동작이 달라질 수 있어서, **템플릿에 적힌 버전을 바꾸지 않는다.**
- 도구마다 문법은 달라도 **언제, 어디서, 어떤 단계로**를 적는 구조는 같다. GitLab CI/CD, Jenkins, Cloud Build를 만나도 같은 눈으로 읽으면 된다.

### 트리거 세 가지

| 트리거 | 언제 도는가 | 쓴 곳 |
|---|---|---|
| `push` (branches: main) | main에 커밋이 들어올 때. **PR을 머지하면 main에 커밋이 생긴다** | `deploy.yml` |
| `pull_request` | PR이 열리거나 PR에 커밋이 더해질 때 | `hello.yml` |
| `workflow_dispatch` | Actions 탭에서 사람이 실행 버튼을 누를 때. **파일이 main에 있어야** 버튼이 생긴다 | `hello.yml` |

### 러너가 알려 준 두 가지

- 러너는 **실행마다 새로 준비되는 빈 컴퓨터**다. 코드를 내려받기 전에 `ls -a`를 하면 `.`과 `..`만 있다. 그래서 내 컴퓨터가 꺼져 있어도 배포되고, **로컬에만 있는 파일이나 커밋하지 않은 변경은 섞이지 않는다.** `.env`도 커밋되지 않으니 러너에 없다.
- **단계 하나가 실패하면 뒤 단계는 건너뛴다.** 그리고 상태 체크가 빨간 X여도 **머지 버튼은 그대로 눌린다.** 상태 체크는 결과를 보여 줄 뿐 막지 않는다. 막는 설정(브랜치 보호 규칙)은 5번 노드에서 건다.

## 4. 브랜치 → PR → 머지가 곧 배포 통제 지점

배포 워크플로를 넣고 나면 **main에 들어간 커밋은 곧바로 사용자에게 나간다.** 그래서 main을 직접 고치지 않는다.

| 번호 | 단계 | 명령 / 확인 위치 |
|---|---|---|
| 1 | 브랜치 만들기 (main과 분리된 작업 공간) | `git switch -c 이름` |
| 2 | 커밋 | `git commit` |
| 3 | 푸시 (내 브랜치를 GitHub에 올림) | `git push` |
| 4 | PR (main에 합쳐 달라는 요청, 바뀐 줄 검토) | `gh pr create` |
| 5 | 머지 | `gh pr merge` |
| 6 | 워크플로 실행 (자동) | GitHub > Actions 탭 |
| 7 | 새 리비전 (자동) | Cloud Run > 업데이트 기록 탭 |
| 8 | `/version`의 커밋이 머지 커밋과 같은지 | 브라우저 |

PR 화면에는 어느 파일의 어느 줄이 바뀌었는지 남는다. 나중에 무엇이 언제 배포됐는지 찾을 때 PR 목록의 **Closed** 탭을 연다.

## 5. 키 파일 없이 배포 권한 주기: WIF

러너는 Google Cloud 계정이 없다. 그래서 Google Cloud가 "이 요청은 배포해도 되는 쪽에서 왔다"고 믿을 근거가 필요하다.

> **한 문장 요약**: 내 프로젝트에 "GitHub Actions가 발급한 토큰 중 **내 저장소에서 온 것만** 받는다"는 **공급자**를 만들고, 그렇게 들어온 신원에게 **배포 서비스 계정을 쓸 권한**을 준다.

그러면 내 저장소의 워크플로만, **배포할 때마다 새로 받는 짧은 토큰**으로 배포 서비스 계정의 권한을 빌려 배포한다. 서비스 계정 키 파일처럼 오래 남는 값은 GitHub에도 Google Cloud에도 저장하지 않는다.

### 배포할 때마다 일어나는 인증

```text
러너 ──(1) 토큰 요청 (id-token: write)──▶ GitHub OIDC 발급자
     ◀─(2) OIDC 토큰 (몇 분 유효)─────────
     ──(3) 토큰 제출──────────────────────▶ 공급자 friend-agent-repo (풀 github)
     ◀─(4) 연동 토큰 ─────────── [검사 ①] GitHub이 서명했나? 내 저장소인가?
     ──(5) "github-deployer로 행동하겠다"─▶ Google Cloud
     ◀─(6) 액세스 토큰 (1시간) ── [검사 ②] 내 저장소 신원에 workloadIdentityUser가 있나?
     ──(7) friend-agent 배포 (github-deployer의 역할만큼)──▶ Cloud Run
```

| 검사 | 무엇을 정하나 | 걸리면 |
|---|---|---|
| ① 공급자 조건 | 이 토큰이 Google Cloud **안으로 들어올 수 있나** | 다른 저장소의 토큰이 여기서 거절된다 |
| ② 권한 연결 | 들어온 신원이 **어느 서비스 계정을 쓸 수 있나** | 연결이 없는 신원이 여기서 거절된다 |

검사가 두 번인 이유는 확인하는 대상이 다르기 때문이다. 그래서 **설정 명령에는 내 저장소 이름이 공급자 조건과 권한 연결 두 곳에** 들어간다.

- **OIDC 토큰**: GitHub이 "이 토큰은 어느 저장소의 어느 워크플로에서 나왔다"고 서명한 신원 토큰이다. 이걸 받는 권한이 워크플로의 `id-token: write`다.
- **연동 토큰**: GitHub 토큰을 공급자 규칙으로 확인한 뒤 Google Cloud가 바꿔 내주는 토큰이다.
- **액세스 토큰**: Google Cloud에 배포 같은 요청을 보낼 때 내미는 토큰이다. 1시간 뒤 만료된다.

### WIF를 이루는 세 가지

| 구성 | 하는 일 | 이번 실습의 이름 |
|---|---|---|
| 풀 (Workload Identity Pool) | 바깥에서 오는 신원을 받아들이는 묶음. 자체 권한은 없다 | `github` |
| 공급자 (Provider) | 풀 안의 규칙. 토큰을 받을지 정한다 (검사 ①). 콘솔 표기 "공급업체", "제공업체" | `friend-agent-repo` |
| 권한 연결 | 내 저장소 신원이 배포 서비스 계정을 가장할 수 있게 한다 (검사 ②) | `roles/iam.workloadIdentityUser` |

> 저장소 이름은 **대소문자까지** 정확해야 한다. GitHub 주소는 대소문자를 가리지 않지만 Google Cloud 조건은 가린다. 그리고 **계정 이름까지만 적으면 그 계정의 모든 저장소가 배포할 수 있게 된다.**

### 쓰지 않는 방법: 서비스 계정 키 파일

키 파일(JSON)을 GitHub 시크릿에 넣는 방법도 있지만 쓰지 않는다. **키 파일은 만료 기한이 없어서**, 새어 나가면 기간 제한 없이 누구나 그 계정으로 행동할 수 있다. WIF는 매번 몇 분, 한 시간짜리 토큰만 오간다.

## 6. 서비스 계정을 셋으로 나누는 이유

**서비스 계정**은 사람이 아니라 프로그램이 쓰는 Google Cloud 계정이다. 이메일 주소로 구분하고, 비밀번호로 로그인하지 않으며, 할 수 있는 일은 준 역할로 정해진다. 러너나 Cloud Run 서비스는 내 계정으로 로그인할 수 없으니, 서비스 계정을 정해 주고 그 권한으로 행동하게 한다.

| 계정 | 언제 쓰이나 | 가진 권한 |
|---|---|---|
| 배포 `github-deployer` | 머지할 때마다 몇 분 | 소스 배포 `run.sourceDeveloper`, API 사용 `serviceusage.serviceUsageConsumer`, 런타임·빌드 계정 지정 `iam.serviceAccountUser` (**두 계정에만**) |
| 빌드 `friend-agent-builder` | Cloud Build가 소스에서 이미지를 만들 때 | 빌드 `run.builder` |
| 런타임 `friend-agent-runtime` | 서비스가 실행되는 내내 | 시크릿 `llm-api-key` **하나만** 읽기 |

- **배포와 런타임을 합치면**: 인터넷에서 요청을 받는 서비스가 배포 권한까지 갖게 되고, 워크플로에 한 줄만 추가해도 LLM API 키를 꺼낼 수 있게 된다.
- **기본 서비스 계정을 계속 쓰면**: 기본 계정(`<번호>-compute@developer.gserviceaccount.com`)은 Compute Engine 기본 서비스 계정과 같은 계정이고, 조직 없이 만든 프로젝트에서는 **Editor가 붙어 있는 경우가 많다.** 그 계정으로 빌드나 실행을 하면 사실상 Editor 권한으로 일하는 셈이다. 그래서 빌드 계정도 따로 만들고, 배포 계정에는 기본 계정을 쓸 권한을 주지 않는다.
- 2번 노드에서 기본 계정에 줬던 `llm-api-key` 읽기 권한은 이번 노드 마지막에 **회수**한다.
- **서비스 계정 가장(impersonation)**: 다른 서비스 계정의 권한으로 잠시 행동하는 것이다. 러너는 `github-deployer`를 가장하고, `github-deployer`는 `serviceAccountUser`로 런타임·빌드 계정을 지정한다.

### 권한 명령을 실행하기 전 점검 목록

에이전트는 권한 오류가 나면 **더 넓은 역할을 주는 쪽으로 해결하려 할 때가 많다.** 그래서 명령마다 이 표로 먼저 본다.

| 확인할 것 | 걸리면 |
|---|---|
| 서비스 계정 키 파일을 만드는가 (`keys create`) | 실행하지 않는다. WIF로 하라고 다시 요청한다 |
| Owner, Editor 같은 **기본 역할**을 주는가 | 실행하지 않는다. 역할 표와 대조한다 |
| 권한을 거는 범위가 역할 표와 같은가 | 프로젝트 전체에 거는 역할은 `run.builder`, `run.sourceDeveloper`, `serviceUsageConsumer` 세 개뿐이다 |
| 템플릿과 다른 버전의 액션을 쓰는가 (`@v1`, `@v2`) | 실행하지 않는다 |
| 무언가를 삭제하는가 | 지우는 대상의 이름을 확인하고 판단한다 |

### IAM 변경은 바로 적용되지 않는다

풀, 공급자, 권한 연결 같은 IAM 변경은 보통 몇 분, 길면 **7분 넘게** 걸려야 적용된다(**전파 지연**). 인증이나 배포 단계가 권한 오류로 실패하면 몇 분 기다렸다 다시 돌리고, 그래도 안 되면 오류 메시지의 계정과 저장소 이름이 넣은 값과 같은지부터 비교한다.

## 7. 배포 워크플로 한 줄씩 읽기

```yaml
name: deploy

on:
  push:
    branches: [main]          # 언제: main에 커밋이 들어올 때 (= PR 머지)

permissions:
  contents: read              # 코드 읽기
  id-token: write             # OIDC 토큰 받기 → 키 파일 없이 인증

jobs:
  deploy:
    runs-on: ubuntu-latest    # 어디서: 매번 새로 준비되는 리눅스 러너
    steps:
      - uses: actions/checkout@v7            # 1. 커밋된 코드 받기

      - id: auth
        uses: google-github-actions/auth@v3  # 2. WIF로 인증
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.DEPLOY_SA }}

      - id: deploy
        uses: google-github-actions/deploy-cloudrun@v3   # 3. 소스 배포
        with:
          service: friend-agent
          region: us-central1
          project_id: ${{ vars.GCP_PROJECT_ID }}
          source: .
          env_vars: |
            COMMIT_SHA=${{ github.sha }}     # 이번 배포의 커밋 SHA
          flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }}

      - name: 배포 주소
        run: echo "배포된 주소 ${{ steps.deploy.outputs.url }}"   # 4. 주소 출력
```

- 저장소마다 다른 값은 모두 **저장소 변수**(`vars.*`)로 읽는다. 그래서 템플릿 파일을 그대로 복사하면 되고 **고칠 곳이 없다.**
- 변수 다섯 개(`GCP_PROJECT_ID`, `WIF_PROVIDER`, `DEPLOY_SA`, `RUNTIME_SA`, `BUILD_SA`)는 비밀이 아니므로 **Secrets가 아니라 Variables**에 넣는다.
- `COMMIT_SHA=${{ github.sha }}`는 이번 배포를 만든 커밋 SHA를 서비스 환경변수로 넣는다. 에이전트 서비스의 `/version`이 이 값을 돌려주므로, **지금 돌고 있는 버전이 어느 커밋인지 브라우저에서 바로 알 수 있다.**
- 워크플로는 소스를 올리며 배포를 요청할 뿐이고, **이미지는 Cloud Build가 buildpacks로 알아서 만든다.** 이미지 안에 무엇이 들어갈지는 아직 내가 정하지 않았다(6번 노드의 Dockerfile로 이어진다).

## 8. 자동 배포가 막아 주는 것과 못 막는 것

머지가 곧 배포가 되면, **잘못된 변경도 같은 속도로 나간다.** 교안은 일부러 잘못된 변경 두 개를 머지해 본다.

| | 시작하지 않는 변경 | 시작은 되지만 틀린 변경 |
|---|---|---|
| 패치 | `rename-key.patch`: 키 환경변수 이름을 `LLM_API_KEY` → `OPENAI_API_KEY` | `reminder-timezone.patch`: 약속 시각에서 시간대 정보를 빼는 한 줄 |
| 로컬에서는 | `.env` 이름만 같이 바꾸면 잘 돈다 | 08:00으로 제대로 저장된다 |
| Actions 결과 | 배포 단계 **실패 (빨간색)** | **성공 (초록색)** |
| 사용자에게 보인 것 | **변화 없음.** 이전 리비전이 계속 답한다 | 아침 8시 약속이 **17:00**으로 저장된다 |
| 원인을 찾은 곳 | Cloud Run 로그의 오류 줄 | 화면의 약속 안내, 로컬과 비교 |
| 되돌린 방법 | Revert PR | Revert PR |

### 시작하지 않는 변경은 왜 사용자에게 안 보였나

Cloud Run은 새 리비전이 **스타트업 프로브**(새 인스턴스가 요청을 받을 준비가 됐는지 확인하는 검사)를 통과해야 트래픽을 넘긴다. 키를 못 찾고 꺼진 새 리비전은 **트래픽 0%**로 남고, 이전 리비전이 100%를 계속 처리한다.

> 그래도 main은 되돌려야 한다. main에 시작하지 않는 코드가 남아 있으면 **다음에 머지하는 다른 변경의 배포도 똑같이 실패한다.**

### 시작은 되지만 틀린 변경은 왜 그대로 나갔나

시간대를 뺀 시각은 **코드가 도는 컴퓨터의 시간대**로 읽힌다. 로컬은 한국 시간, Cloud Run 서버는 **UTC**다. 한국 08:00이 서버에서 UTC 08:00으로 저장되고, 화면에서 한국 시간으로 바꿔 보여 줄 때 9시간이 더해져 17:00이 된다. 앱은 정상적으로 시작했으니 **배포 단계에서 걸릴 게 없었다.**

- 이걸 머지 전에 잡으려면 사람의 눈이 아니라 **테스트**가 있어야 한다. 5번 노드의 CI 테스트로 이어진다.
- 지금은 약속이 인스턴스 메모리에만 있어서 새 리비전이 뜨면 잘못된 약속도 사라진다. **데이터베이스에 저장하는 서비스였다면 코드를 되돌려도 잘못 저장된 데이터는 그대로 남아** 따로 찾아 고쳐야 한다.

### Revert: 되돌리기도 PR로 남긴다

머지된 PR의 **Revert** 버튼을 누르면 그 PR이 바꾼 줄을 반대로 되돌리는 새 브랜치와 PR 화면이 만들어진다. 그 PR을 머지하면 main이 원래 코드로 돌아가고, 다시 자동 배포된다.

- 에이전트가 `git revert`로 커밋을 만들어 PR로 올려도 결과는 같다.
- **main에 직접 푸시해서 되돌리겠다는 제안은 받지 않는다.** 되돌린 기록도 PR로 남겨야 나중에 무엇이 언제 나갔다 돌아왔는지 찾을 수 있다.

---

# 2부. 핵심 개념 정리

**CI (지속적 통합)**
: 변경을 작게 나눠 main에 자주 합치고, 합치기 전마다 같은 테스트를 자동으로 돌려 문제를 작을 때 찾는 방식이다. 결과는 PR의 상태 체크로 남는다. 이 노드에서는 개념만 다루고, 실제 CI 테스트는 5번 노드에서 붙인다.

**CD (지속적 전달 / 지속적 배포)**
: 지속적 전달은 배포 가능한 상태까지 자동화하고 실제 배포는 사람이 정한다. 지속적 배포는 main에 합쳐지는 즉시 사용자에게 나간다. 핵심은 배포 방법이 저장소 파일에 적혀 있어서 누가 머지해도 같고 기록이 남는다는 점이다. 이 노드에서는 `deploy.yml`로 지속적 배포를 만들었다.

**GitHub Actions 워크플로**
: `.github/workflows/`의 YAML 파일로 트리거(`on`), 러너(`runs-on`), 작업(`jobs`), 단계(`steps`), 권한(`permissions`)을 정한다. 러너는 실행마다 새로 준비되는 빈 컴퓨터라 커밋된 파일만 받는다. 단계 하나가 실패하면 뒤 단계는 건너뛴다.

**브랜치 → PR → 머지**
: main을 직접 고치지 않고 브랜치에서 커밋·푸시한 뒤, PR로 바뀐 줄을 확인하고 머지한다. 머지가 곧 배포이므로 이 흐름이 배포를 통제하는 지점이고, PR 목록이 "무엇이 언제 나갔나"의 기록이 된다.

**OIDC 토큰과 `id-token: write`**
: GitHub이 "어느 저장소의 어느 워크플로에서 나왔다"고 서명한, 몇 분짜리 신원 토큰이다. 러너는 Google Cloud 계정이 없으므로 이 토큰을 내밀어 인증한다. 받으려면 워크플로에 `id-token: write`가 있어야 한다.

**Workload Identity Federation (WIF)**
: 풀(신원을 담는 묶음), 공급자(토큰을 받을지 정하는 규칙, 검사 ①), 권한 연결(`workloadIdentityUser`, 검사 ②)로 Google Cloud 바깥 프로그램이 키 파일 없이 서비스 계정 권한을 쓰게 한다. 저장소 이름은 두 곳에 대소문자까지 정확하게 들어가야 한다.

**서비스 계정 분리와 최소 권한 원칙**
: 배포(`github-deployer`), 빌드(`friend-agent-builder`), 실행(`friend-agent-runtime`) 계정을 나눠 각자 필요한 역할만 준다. Editor가 붙어 있을 수 있는 기본 서비스 계정은 빌드와 실행에 쓰지 않고, 그 계정의 시크릿 읽기 권한은 회수한다.

**서비스 계정 가장 (impersonation)**
: 다른 서비스 계정의 권한으로 잠시 행동하는 것이다. 러너는 연동 토큰으로 `github-deployer`를 가장해 1시간짜리 액세스 토큰을 받는다.

**배포 결과 추적**
: 워크플로가 `github.sha`를 `COMMIT_SHA`로 넣고 `/version`이 그 값을 돌려준다. 실행 로그 → 리비전(트래픽 100%, 서비스 계정) → Cloud Build 실행 계정 → `/version` 커밋 순서로 이어서 확인한다. 감사 로그에는 배포 주체와 저장소·브랜치까지 남는다.

**스타트업 프로브와 Revert**
: 새 리비전이 스타트업 프로브를 통과해야 트래픽이 넘어가므로, 시작하지 않는 변경은 사용자에게 드러나지 않는다. 하지만 main에 남아 다음 배포를 망가뜨리므로 Revert PR로 되돌린다. 시작은 되지만 틀린 변경은 자동 배포가 막지 못한다.

---

# 3부. 용어 정리

### CI/CD

| 용어 | 뜻 |
|---|---|
| 수동 배포 | 사람이 직접 배포 명령을 실행하는 방식 |
| 통합 (integration) | 여러 변경을 main 하나로 합치는 일 |
| CI (Continuous Integration) | 합치기 전마다 같은 테스트를 자동으로 돌리는 방식 |
| 상태 체크 (status check) | PR 화면에 표시되는 CI 결과. 보여 줄 뿐 머지를 막지 않는다 |
| 지속적 전달 (Continuous Delivery) | 배포 가능한 상태까지 만들고, 실제 배포는 사람이 버튼으로 정한다 |
| 지속적 배포 (Continuous Deployment) | 사람의 결정 없이 main에 합쳐지는 즉시 나간다 |
| 배포 파이프라인 (deployment pipeline) | 코드가 사용자에게 가기까지 거치는 단계를 이어 놓은 것 |

### GitHub Actions

| 용어 | 뜻 |
|---|---|
| GitHub Actions | 저장소에 일이 생기면 정해 둔 명령을 GitHub의 컴퓨터에서 실행하는 기능 |
| 워크플로 (workflow) | 실행할 일 전체를 적은 파일 (`.github/workflows/*.yml`) |
| 트리거 (trigger) | 워크플로를 시작하는 이벤트 (`on:`) |
| `push` / `pull_request` / `workflow_dispatch` | 브랜치에 커밋 / PR 열림·커밋 추가 / 실행 버튼 |
| 작업 (job) | 같은 컴퓨터에서 이어서 실행되는 단계 묶음 |
| 단계 (step) | 작업 안에서 위에서 아래로 실행되는 일 |
| 러너 (runner) | 작업을 실행하는 컴퓨터. 실행마다 새로 준비되고 끝나면 지워진다 |
| 액션 (action) | 남이 만들어 공개한 단계 묶음 (`uses:`). `@v3`는 버전 |
| 변수와 시크릿 (Variables / Secrets) | 워크플로가 읽는 값. 비밀이 아니면 Variables |
| 워크플로 실행 (workflow run) | 한 번 돈 기록과 단계별 로그 |
| Set up job / Complete job / Post 단계 | 러너 준비 / 러너 정리 / 앞 단계가 남긴 설정 정리 |
| Re-run jobs | 실행 화면에서 작업을 다시 돌리는 버튼 |
| `exit 1` | 이 명령이 실패했다고 알리는 줄 |

### Git과 PR

| 용어 | 뜻 |
|---|---|
| 브랜치 (branch) | main과 분리된 작업 공간 |
| 커밋 (commit) | 바꾼 내용을 저장하는 단위 |
| 푸시 (push) | 내 브랜치를 GitHub에 올리는 것 |
| PR (Pull Request) | 이 변경을 main에 합쳐 달라는 요청 |
| 머지 (merge) | main에 합치기. 머지 커밋이 생긴다 |
| 커밋 SHA | 커밋마다 붙는 고유 해시값. `/version`은 40자리, GitHub 첫 화면은 앞 7자리 |
| Revert | 머지된 PR이 바꾼 줄을 반대로 되돌리는 새 PR을 만드는 기능 |
| 패치 파일 (`.patch`) | `git apply`로 적용하는 변경 파일 |

### 인증과 WIF

| 용어 | 뜻 |
|---|---|
| OIDC 토큰 | OpenID Connect 표준을 따르는 신원 토큰. GitHub이 저장소·워크플로를 서명해 발급, 몇 분 유효 |
| `id-token: write` | 워크플로가 OIDC 토큰을 받는 권한 |
| 신원 (identity) | 토큰이 증명하는 요청한 쪽의 정체. 여기서는 내 저장소의 워크플로 |
| Workload Identity Federation (WIF) | 바깥 프로그램이 키 파일 없이 서비스 계정 권한을 쓰게 하는 기능 |
| 풀 (Workload Identity Pool) | 바깥 신원을 받아들이는 묶음 (`github`) |
| 공급자 (Pool Provider) | 풀 안의 규칙. 콘솔 표기 "공급업체", "제공업체" (`friend-agent-repo`) |
| 속성 조건 (Attribute conditions) | 공급자의 규칙. `assertion.repository=='<내 저장소>'` |
| 권한 연결 | 내 저장소 신원에 `roles/iam.workloadIdentityUser`를 주는 것 |
| 연동 토큰 (federated token) | GitHub 토큰을 확인한 뒤 Google Cloud가 바꿔 내주는 토큰 |
| 액세스 토큰 (access token) | Google Cloud에 요청할 때 내미는 토큰. 1시간 뒤 만료 |
| 서비스 계정 가장 (impersonation) | 다른 서비스 계정의 권한으로 잠시 행동하는 것 |
| 서비스 계정 키 파일 (JSON) | 만료 기한이 없는 인증 파일. 만들지 않는다 |
| IAM 전파 지연 (propagation) | IAM 변경이 적용되기까지 몇 분, 길면 7분 넘게 걸리는 것 |

### 서비스 계정과 역할

| 용어 | 뜻 |
|---|---|
| 서비스 계정 (service account) | 프로그램이 쓰는 Google Cloud 계정. 이메일 주소로 구분 |
| 배포 서비스 계정 | `github-deployer`. 배포에 쓴다 |
| 빌드 서비스 계정 | `friend-agent-builder`. Cloud Build가 이미지를 만들 때 쓴다 |
| 런타임 서비스 계정 | `friend-agent-runtime`. 서비스가 실행되는 동안 쓴다 |
| 기본 서비스 계정 | `<번호>-compute@developer.gserviceaccount.com`. Editor가 붙어 있는 경우가 많다 |
| 기본 역할 (basic role) | Owner, Editor처럼 프로젝트 전체에 넓은 권한을 주는 역할 |
| 최소 권한 원칙 | 필요한 일에 필요한 권한만 주는 원칙 |
| 권한 회수 (revoke) | 이미 준 권한을 다시 지우는 것 |
| `roles/run.sourceDeveloper` | Cloud Run 소스 개발자. 소스 배포 |
| `roles/serviceusage.serviceUsageConsumer` | 서비스 사용량 소비자. Google Cloud API 사용 |
| `roles/iam.serviceAccountUser` | 다른 서비스 계정을 지정(사용)할 권한 |
| `roles/run.builder` | 소스에서 이미지를 빌드해 Artifact Registry에 올리는 역할 |
| `roles/secretmanager.secretAccessor` | 시크릿 읽기 |
| `roles/iam.workloadIdentityUser` | 외부 신원이 서비스 계정을 가장할 수 있게 하는 역할 |

### 운영과 추적

| 용어 | 뜻 |
|---|---|
| 스타트업 프로브 (startup probe) | 새 인스턴스가 요청을 받을 준비가 됐는지 Cloud Run이 확인하는 검사 |
| UTC (세계 표준시) | Cloud Run 서버의 시간대. 한국보다 9시간 느리다 |
| 감사 로그 (audit log) | Google Cloud가 서비스를 만들거나 바꾸는 작업을 자동으로 남기는 기록 |
| `principalEmail` | 감사 로그에서 작업 주체가 적힌 필드 |
| `serviceAccountDelegationInfo` | 감사 로그에서 가장한 신원(저장소, 브랜치)이 적힌 필드 |

---

# 4부. 실습 정리

전체 흐름은 이렇다.

```text
시작 상태 확인 → README 한 줄로 브랜치·PR·머지 연습
 → hello.yml: PR로 실행 → 로그 읽기 → exit 1로 실패 보기 → 되돌리기 → 머지 후 버튼 실행
 → 서비스 계정 3개 → 풀·공급자·권한 연결 → 저장소 변수 5개 → 콘솔에서 확인
 → deploy.yml PR 머지 = 첫 자동 배포 → 로그·리비전·빌드 계정·/version 확인
 → 기본 서비스 계정의 시크릿 권한 회수
 → 잘못된 변경 2개 머지 → Revert PR로 되돌리기
```

## 실습 1. 시작 상태 확인

```bash
gcloud config list                                                      # 계정, 프로젝트, 리전
git remote -v                                                           # 내 공개 저장소
gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"
gcloud secrets describe llm-api-key --format "value(name)"
```

서비스 URL이 나오고, 그 URL에서 캐릭터 화면이 보이면 준비가 끝난 것이다.

## 실습 2. README 한 줄로 브랜치 → PR → 머지 연습

배포 워크플로가 없을 때 흐름부터 익힌다.

```bash
git switch main && git pull
git switch -c readme-owner-note
# README.md 맨 아래에 한 줄 추가
git add README.md
git commit -m "README에 저장소 설명 한 줄 추가"
git push -u origin readme-owner-note
gh pr create --base main --title "README에 저장소 설명 한 줄 추가" --body "README.md 맨 아래에 저장소 설명을 한 줄 추가한다"

gh pr view --web                       # 바뀐 파일 탭에서 초록(추가)/빨강(삭제) 확인
gh pr merge --merge --delete-branch
git switch main && git pull
```

- **main으로 바로 푸시하거나 `--force`가 붙은 명령은 실행하지 않는다.**
- 성공하면 PR이 **Merged**로 바뀌고 커밋 기록 맨 위에 머지 커밋이 생긴다.

## 실습 3. 첫 워크플로 `hello.yml`

Google Cloud에 아무것도 하지 않는 연습용 워크플로다.

```yaml
# .github/workflows/hello.yml
name: hello

on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: 러너 정보 보기
        env:
          BRANCH: ${{ github.head_ref || github.ref_name }}
        run: |
          echo "시작한 이벤트: ${{ github.event_name }}"
          echo "브랜치: $BRANCH"
          uname -a
          python3 --version
          echo "코드를 내려받기 전 파일 목록:"
          ls -a

      - name: 저장소 코드 내려받기
        uses: actions/checkout@v7

      - name: 내려받은 파일 보기
        run: |
          ls
          if [ -f .env ]; then echo ".env 있음"; else echo ".env 없음"; fi
```

```bash
git switch main && git pull
git switch -c add-hello-workflow
git add .github/workflows/hello.yml
git commit -m "연습용 hello 워크플로 추가"
git push -u origin add-hello-workflow
gh pr create --base main --title "연습용 hello 워크플로 추가" --body "러너 정보와 내려받은 파일을 출력하는 워크플로"
gh run watch
```

- `refusing to allow an OAuth App to create or update workflow ... without workflow scope`로 푸시가 거절되면 `gh auth refresh -s workflow`로 권한을 더하고 다시 푸시한다.
- PR 화면에 `hello` 상태 체크가 노란 점 → 초록 체크로 바뀐다. 파일이 PR에 들어 있기만 해도 도는 건 트리거가 `pull_request`라서다.

**로그에서 볼 것**

| 단계 | 확인할 것 | 의미 |
|---|---|---|
| 러너 정보 보기 | 이벤트 `pull_request`, Ubuntu, 내려받기 전 `.`과 `..`만 | 러너는 매번 새 컴퓨터다 |
| 내려받은 파일 보기 | `app`, `static`, `starter` 폴더, 마지막 줄 `.env 없음` | 커밋된 파일만 온다 |

- Python 버전이 로컬과 다를 수 있다. 러너의 기본 Python은 `.python-version`을 따르지 않기 때문이다. 특정 버전이 필요하면 설치 단계를 따로 적는다.

**실패 보기**: `러너 정보 보기` 단계 맨 아래에 `exit 1`을 넣어 푸시한다.

```bash
git commit -am "hello 워크플로 실패 확인"
git push && gh run watch
# 확인 후 되돌리기
git revert --no-edit HEAD
git push && gh run watch
```

- 실패한 단계에 `Process completed with exit code 1`, 그 아래 두 단계는 **회색으로 건너뛰어진다.**
- 상태 체크가 빨간 X여도 **Merge pull request 버튼은 그대로 눌린다.**

**버튼으로 실행**: `workflow_dispatch`는 파일이 main에 있어야 버튼이 생긴다.

```bash
gh pr merge --merge --delete-branch
git switch main && git pull
gh workflow run hello.yml              # Actions 탭의 Run workflow와 같다
gh run watch
```

새 실행의 이벤트 이름이 `workflow_dispatch`로 나오면 된다.

## 실습 4. 배포 권한 설정 (WIF)

설정은 순서대로 한다. 앞의 것이 있어야 뒤의 것을 만들 수 있다.

| 순서 | 만드는 것 | 어디에 |
|---|---|---|
| 1 | 런타임·빌드 서비스 계정과 역할 | Google Cloud IAM |
| 2 | 배포 서비스 계정과 권한 네 개 | Google Cloud IAM |
| 3 | 풀 `github` | Google Cloud IAM |
| 4 | 공급자 `friend-agent-repo`와 조건 | 풀 안 |
| 5 | 권한 연결 | `github-deployer` 계정 |
| 6 | 저장소 변수 다섯 개 | GitHub 저장소 설정 |

**A. 서비스 계정 세 개**

```bash
PROJECT_ID=<PROJECT_ID>
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
REPO=<GitHub 계정>/<저장소 이름>          # 대소문자 그대로

# WIF에 쓰는 API 네 개
gcloud services enable iam.googleapis.com cloudresourcemanager.googleapis.com iamcredentials.googleapis.com sts.googleapis.com --project $PROJECT_ID

# 런타임 계정 + 시크릿 하나 읽기
gcloud iam service-accounts create friend-agent-runtime --project $PROJECT_ID --display-name "friend-agent 실행용"
gcloud secrets add-iam-policy-binding llm-api-key --project $PROJECT_ID \
  --member "serviceAccount:friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com" --role roles/secretmanager.secretAccessor

# 빌드 계정 + 빌드 역할
gcloud iam service-accounts create friend-agent-builder --project $PROJECT_ID --display-name "friend-agent 빌드용"
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com" --role roles/run.builder

# 배포 계정 + 소스 배포, API 사용
gcloud iam service-accounts create github-deployer --project $PROJECT_ID --display-name "GitHub Actions 배포용"
DEPLOYER=github-deployer@$PROJECT_ID.iam.gserviceaccount.com
gcloud projects add-iam-policy-binding $PROJECT_ID --member "serviceAccount:$DEPLOYER" --role roles/run.sourceDeveloper
gcloud projects add-iam-policy-binding $PROJECT_ID --member "serviceAccount:$DEPLOYER" --role roles/serviceusage.serviceUsageConsumer

# 배포 계정이 런타임·빌드 계정을 지정할 수 있게 (두 계정에만)
gcloud iam service-accounts add-iam-policy-binding friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com --project $PROJECT_ID \
  --member "serviceAccount:$DEPLOYER" --role roles/iam.serviceAccountUser
gcloud iam service-accounts add-iam-policy-binding friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com --project $PROJECT_ID \
  --member "serviceAccount:$DEPLOYER" --role roles/iam.serviceAccountUser
```

계정을 만든 바로 다음 줄에서 "계정이 없다"는 오류가 나면 1분쯤 기다렸다 그 줄부터 다시 한다.

**B. 풀, 공급자, 권한 연결**

```bash
# 풀
gcloud iam workload-identity-pools create github --project $PROJECT_ID --location global --display-name "GitHub Actions"

# 공급자: 내 저장소에서 온 토큰만 받는다 (검사 ①)
gcloud iam workload-identity-pools providers create-oidc friend-agent-repo --project $PROJECT_ID --location global \
  --workload-identity-pool github --display-name "friend-agent 저장소" \
  --issuer-uri "https://token.actions.githubusercontent.com" \
  --attribute-mapping "google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.repository_owner=assertion.repository_owner" \
  --attribute-condition "assertion.repository=='$REPO'"

# 권한 연결: 내 저장소 신원이 배포 계정을 가장할 수 있게 (검사 ②)
gcloud iam service-accounts add-iam-policy-binding $DEPLOYER --project $PROJECT_ID --role roles/iam.workloadIdentityUser \
  --member "principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository/$REPO"
```

실행 전에 두 곳의 저장소 이름이 **대소문자까지** 내 저장소와 같은지 본다.

**C. 저장소 변수 다섯 개**

```bash
WIF_PROVIDER=$(gcloud iam workload-identity-pools providers describe friend-agent-repo --project $PROJECT_ID --location global --workload-identity-pool github --format 'value(name)')

gh variable set GCP_PROJECT_ID --body "$PROJECT_ID"
gh variable set WIF_PROVIDER --body "$WIF_PROVIDER"
gh variable set DEPLOY_SA --body "$DEPLOYER"
gh variable set RUNTIME_SA --body "friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com"
gh variable set BUILD_SA --body "friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com"
gh variable list
```

GitHub 저장소 > Settings > Secrets and variables > Actions > **Variables** 탭에 다섯 개가 보이면 된다.

**D. 콘솔에서 확인 (보기만 하고 바꾸지 않는다)**

| 화면 | 확인할 것 |
|---|---|
| IAM 및 관리자 > 워크로드 아이덴티티 제휴 > `GitHub Actions` > 공급업체 > `friend-agent 저장소` 수정 | 속성 조건에 `assertion.repository=='<내 저장소>'`가 있는가 (확인 후 **취소**) |
| IAM 및 관리자 > 서비스 계정 > 세 계정의 키 탭 | **키가 하나도 없는가** |
| IAM 및 관리자 > IAM > `github-deployer` | 역할이 Cloud Run 소스 개발자, 서비스 사용량 소비자 **두 개뿐**이고 Owner, Editor가 없는가 |

`serviceAccountUser` 두 개는 프로젝트가 아니라 두 서비스 계정에 걸었으므로 IAM 화면에는 안 나온다.

## 실습 5. 머지하면 배포되는 워크플로

```bash
git switch main && git pull
git switch -c add-deploy-workflow
mkdir -p .github/workflows
cp starter/workflows/deploy.yml .github/workflows/deploy.yml
git add .github/workflows/deploy.yml
git commit -m "main 머지 시 Cloud Run 자동 배포"
git push -u origin add-deploy-workflow
gh pr create --base main --title "main 머지 시 Cloud Run 자동 배포" --body "starter/workflows/deploy.yml 을 그대로 복사한다"
```

에이전트가 파일을 "내 저장소에 맞게" 고치겠다고 하면 무엇을 바꾸는지 먼저 묻는다. 저장소마다 다른 값은 모두 변수로 읽으므로 **고칠 곳이 없다.**

**머지 전에 PR에서 볼 것**

| 볼 곳 | 확인할 것 |
|---|---|
| `on` | main에 대한 `push`만 있는가 |
| `permissions` | `contents: read`, `id-token: write` 두 줄뿐인가 |
| `uses` | `checkout@v7`, `auth@v3`, `deploy-cloudrun@v3`인가 |
| `service`, `region` | `friend-agent`, `us-central1`인가 |
| `flags` | 런타임·빌드 서비스 계정을 지정하는가 |

```bash
gh pr merge --merge --delete-branch    # 이 머지가 곧 첫 자동 배포
gh run watch
```

checkout, auth, deploy, 배포 주소 단계가 모두 초록 체크로 끝나고 마지막에 주소가 찍히면 성공이다.

**실패했을 때**

| 증상 | 원인 | 조치 |
|---|---|---|
| `auth` 단계 실패 | IAM 전파가 아직 안 끝남, 또는 공급자 조건의 저장소 이름이 다름 | 기다리거나 이름 확인 |
| `Unable to acquire impersonated credentials` | 권한 연결의 저장소 이름이 다르거나 전파 전 | 이름 수정 또는 대기 후 **Re-run jobs** |
| `Invalid service account value` | 변수 `BUILD_SA`가 없음 | 변수 추가 |
| `does not have permission to check details of build service account` | 배포 계정이 빌드 계정을 쓸 권한이 빠짐 | 그 권한 추가. **기본 서비스 계정 권한을 주는 것으로 해결하지 않는다** |

**배포 결과를 이어서 확인하기**

| 순서 | 어디서 | 확인할 것 |
|---|---|---|
| 1 | Cloud Run > friend-agent > 업데이트 기록 탭 | 새 리비전이 트래픽 100% |
| 2 | 새 리비전 패널 > 보안 탭 > ID 및 암호화 | 서비스 계정이 `friend-agent-runtime` |
| 3 | Cloud Build > 기록 > 최근 빌드 > 실행 세부정보 | 빌드 계정이 `friend-agent-builder` |
| 4 | `<서비스 URL>/version` | `commit` 앞 7자리가 GitHub 최신 커밋과 같다 |
| 5 | 서비스 화면 | 캐릭터와 대화해서 답이 온다 (런타임 계정으로 키를 읽음) |

**기본 서비스 계정의 시크릿 권한 회수**

```bash
gcloud secrets remove-iam-policy-binding llm-api-key --project $PROJECT_ID \
  --member "serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com" --role roles/secretmanager.secretAccessor
gcloud secrets get-iam-policy llm-api-key --project $PROJECT_ID    # friend-agent-runtime 하나만 보여야 한다
```

회수한 뒤 다시 말을 걸어 답이 오면, 에이전트 서비스는 이제 **자기 전용 계정으로만** 키를 읽는 것이다.

## 실습 6. 잘못된 변경 머지하고 되돌리기

**A. 시작하지 않는 변경**

```bash
git switch main && git pull
git switch -c rename-key
git apply starter/incidents/rename-key.patch
git commit -am "LLM API 키 환경변수 이름을 OPENAI_API_KEY 로 변경"
git push -u origin rename-key
gh pr create --base main --title "LLM API 키 환경변수 이름 변경" --body "starter/incidents/rename-key.patch"
gh pr merge --merge --delete-branch
gh run watch
```

배포 단계가 빨간색으로 끝나지만 서비스는 그대로 답한다. Cloud Run 로그의 오류 줄에서 키를 못 찾아 종료한 것을 확인한다.

**Revert PR로 되돌리기**

1. Pull requests > **Closed** 탭에서 "LLM API 키 환경변수 이름 변경" PR을 연다.
2. **Revert** 버튼을 누른다.
3. 제목이 `Revert "LLM API 키 환경변수 이름 변경"`인지 보고 Create pull request.
4. 바뀐 파일 탭에서 `OPENAI_API_KEY`가 `LLM_API_KEY`로 돌아가는지 확인한다.
5. 머지하고 Actions에서 새 배포가 초록색으로 끝나는지 본다.

**B. 시작은 되지만 틀린 변경**

```bash
git switch main && git pull
git switch -c reminder-timezone
git apply starter/incidents/reminder-timezone.patch
git commit -am "약속 시각 저장 형식 단순화"
git push -u origin reminder-timezone
gh pr create --base main --title "약속 시각 저장 형식 단순화" --body "starter/incidents/reminder-timezone.patch"
gh pr merge --merge --delete-branch
gh run watch
```

배포는 초록색이다. "내일 아침 8시에 물 마시라고 알려 줘"를 보내면 약속이 **다음 날 17:00**으로 저장된다. 같은 Revert 방법으로 되돌리고, 다시 보내 08:00으로 저장되는지 확인한다.

## 추가 과제

| 과제 | 하는 일 | 확인할 것 |
|---|---|---|
| 1. 기능 하나 자동 배포 | 화면에 커밋 SHA 앞 7자리 표시 같은 작은 기능을 PR로 머지 | 실행 성공, 리비전 100%, `/version` = 머지 커밋, 화면에 기능이 보인다 |
| 2. 다른 저장소에서 배포 시도 | 연습용 저장소에 같은 워크플로·변수를 넣어 돌린다 | `auth` 단계에서 속성 조건 때문에 거절 (**검사 ①**), 리비전 목록 변화 없음 |
| 3. 감사 로그 추적 | 로그 탐색기에서 Cloud Run 관리 활동 기록을 본다 | `principalEmail`이 `github-deployer@...`, `serviceAccountDelegationInfo`에 저장소와 `refs/heads/main` |
| 4. 다른 CD 방법 조사 | Cloud Build 연결, Cloud Deploy, GitLab CI/CD, Jenkins, Argo CD, Vercel 비교 | 실행하는 곳, 순서가 적힌 곳, 권한을 얻는 방법, 비용 |

감사 로그 쿼리는 이렇다. 기간을 직접 배포했던 날까지 넓혀야 한다.

```text
protoPayload.serviceName="run.googleapis.com"
logName:"cloudaudit.googleapis.com%2Factivity"
```

**사람이 배포하면 내 계정이 남고, 자동 배포하면 배포 서비스 계정과 저장소가 남는다.**

## 명령어 한 장 요약

```bash
# 브랜치 → PR → 머지
git switch main && git pull
git switch -c <브랜치>
git add <파일> && git commit -m "<메시지>"
git push -u origin <브랜치>
gh pr create --base main --title "<제목>" --body "<설명>"
gh pr view --web
gh pr merge --merge --delete-branch

# 워크플로 실행
gh run watch
gh run list
gh workflow run hello.yml
gh auth refresh -s workflow             # workflow scope 오류 시

# 되돌리기
git revert --no-edit HEAD

# WIF 설정 결과 확인
gh variable list
gcloud secrets get-iam-policy llm-api-key --project $PROJECT_ID
```

---

# 5부. 복습 질문과 남은 빈칸

## 복습 질문

**Q1.** "main에 합쳐진 코드는 배포할 준비까지 해 두고, 실제로 내보내는 것은 담당자가 승인 버튼으로 정한다." 이 방식의 이름은?

<details><summary>답</summary>
지속적 전달(Continuous Delivery). 승인 없이 바로 나가면 지속적 배포다.
</details>

**Q2.** 배포 워크플로를 넣은 뒤 작업 브랜치에서 PR을 열기만 하고 머지하지 않았다. 배포가 일어날까?

<details><summary>답</summary>
일어나지 않는다. <code>deploy.yml</code>은 main에 커밋이 들어올 때(<code>push</code>)만 실행된다.
</details>

**Q3.** `git push`까지 끝냈지만 PR은 아직 열지 않았다. 변경은 어디에 있나?

<details><summary>답</summary>
GitHub의 작업 브랜치에 있고 main에는 아직 없다.
</details>

**Q4.** `hello` 실행 로그의 마지막 줄이 `.env 없음`인 이유는?

<details><summary>답</summary>
러너는 커밋된 파일만 받는데 <code>.env</code>는 <code>.gitignore</code>에 있어 커밋되지 않았기 때문이다.
</details>

**Q5.** 공급자 규칙을 내 저장소 하나가 아니라 내 GitHub 계정 전체로 걸었다면?

<details><summary>답</summary>
그 계정의 모든 저장소가 배포할 수 있게 된다.
</details>

**Q6.** 배포 계정 `github-deployer`와 런타임 계정 `friend-agent-runtime`을 하나로 합치면 무엇이 달라지나?

<details><summary>답</summary>
인터넷에서 요청을 받는 서비스가 배포 권한까지 갖게 되고, 워크플로에 한 줄만 추가해도 LLM API 키를 꺼낼 수 있게 된다.
</details>

**Q7.** 첫 자동 배포가 빌드 권한 오류로 실패했다. 에이전트가 키 파일 만들기, Editor 주기, `auth@v2`로 바꾸기, 배포 계정에 빌드 계정을 쓸 권한이 있는지 확인하기를 제안했다. 그대로 진행해도 되는 것은?

<details><summary>답</summary>
배포 계정에 빌드 계정을 쓸 권한이 있는지 확인하는 것. 나머지는 모두 점검 목록(키 파일, 기본 역할, 액션 버전)에 걸린다.
</details>

**Q8.** 자동 배포 뒤 `/version`의 `commit`이 GitHub 최신 커밋과 다르다. 가장 먼저 볼 곳은?

<details><summary>답</summary>
Actions 탭의 최신 실행 결과와 리비전 탭의 트래픽.
</details>

**Q9.** 두 잘못된 변경 모두 PR에서 바뀐 줄을 보고 머지했는데, 하나는 사용자에게 안 나갔고 하나는 나갔다. 왜 갈렸고, 두 번째를 머지 전에 잡으려면 무엇이 필요했나?

<details><summary>답</summary>
첫 번째는 앱이 시작하지 않아 스타트업 프로브에서 걸렸고 트래픽이 넘어가지 않았다. 두 번째는 앱이 정상 시작해서 걸리는 장치가 없었다. 머지 전에 "8시 약속은 8시로 저장되는가"를 확인하는 테스트(CI)가 있어야 했다.
</details>

## 꼭 가져갈 것

1. **CI**는 합치기 전에 매번 같은 테스트, **CD**는 합친 코드를 매번 같은 방법으로 배포. 핵심은 배포 방법이 **파일에 적혀 있다**는 것.
2. 워크플로는 **언제(`on`), 어디서(`runs-on`), 무엇을(`steps`), 무엇까지(`permissions`)**로 읽는다.
3. 러너는 매번 새 컴퓨터라 **커밋된 파일만** 배포된다.
4. 키 파일 대신 **WIF**. 저장소 이름은 공급자 조건과 권한 연결 두 곳에 **대소문자까지** 정확하게.
5. 서비스 계정은 **배포, 빌드, 실행 셋으로 나누고** 각자 필요한 역할만. 기본 계정은 쓰지 않고 권한을 회수한다.
6. 배포 결과는 **실행 로그 → 리비전 → 빌드 계정 → `/version`** 순서로 이어서 확인한다.
7. 자동 배포는 **시작하지 않는 변경은 막지만, 시작은 되는데 틀린 변경은 그대로 내보낸다.** 되돌리기도 **PR로** 남긴다.

## 다음 노드로 넘긴 빈칸

이제 PR을 머지하면 사람이 명령을 치지 않아도 배포되고, 배포 권한은 내 저장소 하나와 필요한 역할로 좁혀져 있다. 하지만 아직 남은 것이 있다.

| 남은 빈칸 | 왜 문제인가 | 채우는 곳 |
|---|---|---|
| 머지 전 확인이 PR을 읽는 사람의 눈뿐 | 약속 시각처럼 틀린 변경을 사용자가 먼저 발견한다 | 5번 노드 (CI 테스트, 브랜치 보호 규칙) |
| 사용자에게 나가기 전에 띄워 볼 곳이 없음 | 확인할 수 있는 곳이 곧 실제 서비스다 | 5번 노드 (staging 환경) |
| 이미지를 buildpacks가 알아서 만듦 | Python 버전, 시스템 패키지를 내가 정하지 않았다 | 6번 노드 (Dockerfile) |

아침에는 "푸시하면 배포된다"는 한 줄로만 알던 과정을, 이제는 **트리거, 러너, OIDC 토큰, 서비스 계정, 리비전**으로 나눠 말할 수 있다. 그래서 어느 단계에 무엇을 더 걸어야 할지 정할 수 있다.

{% endraw %}
