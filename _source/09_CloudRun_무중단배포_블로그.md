# [AI 서비스 인 프로덕션] Cloud Run으로 무중단 배포하기: 이론부터 원클릭 롤백까지

> 실습 대상: AI 친구 에이전트 서비스 (staging, production 두 환경), Google Cloud Run `us-central1`
> 도구: Cloud Run, Supabase, Secret Manager, GitHub Actions

## 들어가며

이전 모듈까지 만든 서비스는 PR을 머지하면 GitHub Actions가 이미지를 빌드해서 staging과 production에 배포하는 상태였다. 배포 자체는 자동으로 되었지만, 아래 질문에는 답할 수 없었다.

- 배포하는 동안 사용자가 오류를 겪지는 않았는가?
- 새 버전을 사용자에게 공개하기 전에 나만 먼저 확인할 수는 없는가?
- 새 버전에 문제가 있으면 얼마나 빨리 되돌릴 수 있는가?

이번 모듈의 목표는 **PR 머지와 승인 한 번으로 `0% 배포 → 스모크 테스트 → 100% 전환`이 자동으로 일어나고, 버튼 하나로 롤백할 수 있으며, 배포 중 실패가 0건이라는 것을 숫자로 증명하는 것**이었다.

---

# 1부. 이론

## 1. 리비전과 트래픽

Cloud Run에서 배포는 두 가지 일로 이루어진다.

- **리비전(revision)**: 배포할 때마다 새로 생기는 "이미지 + 설정"의 묶음이다. 이전 리비전은 지워지지 않고 남는다.
- **트래픽 설정**: 각 리비전에 요청을 몇 %씩 보낼지 정한 값이다.

즉, **배포 = 새 리비전 생성 + 트래픽 설정 변경**이다. 직접 Nginx를 운영할 때 했던 일과 비교하면 아래와 같다.

| 직접 운영(Nginx) | Cloud Run |
|---|---|
| Nginx를 로드밸런서로 세움 | Cloud Run이 로드밸런서 역할을 맡음 |
| upstream의 `server` 줄 수정 후 reload | `gcloud run services update-traffic` |
| `weight=3`으로 3:1 분배 | 트래픽 비율을 %로 지정 |
| 사람이 `/health` 확인 | 스타트업 프로브가 확인 |
| 요청이 끝난 뒤 이전 서버 정리 | Cloud Run이 자동으로 정리 |

### 태그 URL

리비전에 태그를 붙이면 `https://green---<서비스 주소>` 형태로 **그 리비전에만 요청을 보내는 주소**가 생긴다. 트래픽이 0%여도 이 주소로 새 리비전을 직접 확인할 수 있다. 이번 모듈에서 가장 많이 쓴 기능이다.

### 트래픽을 옮기는 명령

| 옵션 | 동작 |
|---|---|
| `--to-latest` | 최신 리비전에 100%. 이후 새로 배포한 리비전도 자동으로 트래픽을 받는다 |
| `--to-revisions 리비전=100` | 지정한 리비전에 고정한다 |
| `--to-tags green=100` | 태그가 붙은 리비전으로 옮긴다 |
| `--update-tags`, `--remove-tags` | 태그를 붙이거나 지운다 |

### 트래픽 고정 (자주 실수하는 부분)

`--to-revisions`나 `--to-tags`처럼 특정 리비전을 지정하면 그 설정이 **계속 유지**된다. 이 상태에서는 다음 배포가 성공해도 새 리비전이 0%로 남는다. **워크플로는 초록색인데 사용자는 이전 버전을 쓰는** 상황이 생긴다.

- 확인 방법: `gcloud run services describe <서비스> --format "yaml(status.traffic)"`의 결과에서 100%인 항목에 `latestRevision: true`가 있으면 최신을 따라가는 상태이고, 없으면 고정된 상태다.
- 해제 방법: `update-traffic --to-latest`

## 2. 배포가 끊기는 원인과 막는 방법

옵션 없이 배포하면 Cloud Run은 새 인스턴스를 띄우고, 스타트업 프로브를 통과하면 트래픽 100%를 옮긴다. 이전 인스턴스에는 `SIGTERM`을 보내고 **10초 뒤 강제로 종료**한다.

| 원인 | 설명 | 막는 방법 |
|---|---|---|
| 준비되지 않은 리비전에 요청이 감 | 기본 스타트업 프로브는 **포트(TCP)가 열렸는지만** 확인한다. 앱이 아직 설정을 불러오는 중이어도 준비된 것으로 판단한다 | 앱이 실제로 준비된 뒤에만 200을 주는 `/health`로 `httpGet` 프로브를 건다 |
| 꺼져 있는 리비전으로 옮김 | 인스턴스가 0개면 첫 요청이 콜드 스타트를 기다린다. 최대 인스턴스가 1개면 429가 난다 | 옮기기 전에 태그 URL로 요청을 보내 인스턴스를 미리 켠다 |
| 종료되는 인스턴스의 요청 | SIGTERM 뒤 10초 안에 끝나지 않으면 강제로 끊긴다 | 앱이 SIGTERM을 받으면 처리 중인 요청을 마무리한다 |
| 롤백 | 롤백은 **준비 상태 확인을 건너뛰고** 바로 트래픽을 옮긴다 | 되돌아갈 리비전이 정상인지 먼저 확인한다 |
| DB 스키마 변경 | 두 리비전이 같은 테이블을 쓰므로 한쪽의 변경이 다른 쪽에 바로 영향을 준다 | 확장-축소 패턴(새 열 추가 → 두 열을 함께 쓰는 버전 → 옛 열 삭제) |

무중단 배포의 세 조건인 헬스체크, 그레이스풀 셧다운, DB 호환성 가운데 **DB 호환성은 Cloud Run이 대신 처리해 주지 않는다.**

## 3. 무상태 서비스와 환경 분리

처음 서비스는 대화와 기억을 **인스턴스 메모리**에 저장했다. 새 리비전이 뜨면 대화가 사라지고, 두 리비전이 동시에 돌면 요청마다 보이는 대화가 달라진다. 그래서 모든 리비전이 함께 보는 **Supabase(PostgreSQL + Auth)**로 데이터를 옮겼다.

| 값 | 성격 | 저장 위치 |
|---|---|---|
| 프로젝트 URL | 공개해도 됨 | 일반 환경변수 |
| publishable key | 공개해도 됨 (브라우저 로그인용) | 일반 환경변수 |
| secret key | RLS를 우회해 모든 데이터에 접근 가능 | Secret Manager (서버 전용) |

- 모든 테이블에 RLS가 켜져 있고 공개 정책이 없으므로, 브라우저는 테이블을 직접 읽을 수 없고 서버 API로만 데이터를 다룬다.
- 서비스 계정에는 프로젝트 전체가 아니라 **비밀값 하나마다** `secretAccessor` 권한을 준다.
- **이 구성의 한계**: staging과 production이 같은 런타임 서비스 계정으로 실행되므로, staging 서비스도 production의 secret key를 읽을 수 있다. 데이터는 나눴지만 권한은 나누지 않은 상태다. 환경별로 서비스 계정을 나눠야 완전히 분리된다.

## 4. 블루그린과 카나리

| 방식 | 동작 | 장점 | 단점 |
|---|---|---|---|
| 블루그린 | 새 리비전을 0%로 올려 태그 URL로 확인한 뒤 한 번에 100% | 단순하고, 두 버전이 함께 도는 시간이 짧다 | 문제가 있으면 모든 사용자가 한 번에 영향을 받는다 |
| 카나리 | 10% → 50% → 100%로 조금씩 늘림 | 영향을 받는 사용자가 적다 | 요청 수가 적으면 판단할 근거가 쌓이지 않는다 |

카나리 비율은 **요청 하나하나에 확률로** 적용된다. 요청 수가 적으면 10%로 설정해도 8%, 13%처럼 흔들리고, 같은 사용자도 새로고침할 때마다 다른 버전을 볼 수 있다.

**배포 방식을 고르는 기준**

| 상황 | 맞는 방식 |
|---|---|
| 하루 요청이 수십 건이라 일부만 보내면 숫자가 쌓이지 않음 | 블루그린 |
| 특정 입력이나 일부 사용자에게서만 문제가 드러남 | 카나리 |
| 두 버전이 같은 테이블을 다르게 씀 | 블루그린 |
| 결제처럼 일부 실패도 허용되지 않음 | 카나리 + 엄격한 롤백 기준 |
| 리비전별 오류율을 볼 관측 도구가 없음 | 블루그린 |

사용자가 적은 지금의 서비스는 **블루그린을 자동화**하고, 사용자가 늘면 카나리로 넘어가기로 했다.

## 5. 롤백을 결정하는 신호

롤백 기준은 배포하기 **전에** 정해 둔다.

| 신호 | 보는 것 | 기준 예 |
|---|---|---|
| 오류율 | 새 리비전의 5xx 비율 | 1% 초과 또는 이전의 2배 |
| 지연 시간 | p95, p99 | 이전보다 1초 이상 증가 |
| 핵심 기능 | 로그인, 메시지 전송, 스모크 테스트 | 한 번이라도 실패 |
| 인스턴스 상태 | 시작 실패, 메모리 초과 재시작 | 이전에 없던 일 발생 |
| 사용자와 비용 | 신고, LLM 호출 수, 토큰 비용 | 급증 |

- 평균이나 p50만 보면 일부 요청이 느려진 것을 놓친다.
- **요청 수가 적으면 "실패 0건"은 근거가 되지 못한다.**
- 애매하면 먼저 롤백하고 원인을 찾는다. 롤백도, 다시 전환하는 것도 명령 하나로 끝난다.

## 6. GitHub Actions 자동 배포 구조

- **staging 브랜치에 머지**: 이미지를 빌드하고 staging에 배포한다.
- **main 브랜치에 머지**: 다시 빌드하지 않고, **staging에서 트래픽 100%를 받는 리비전의 이미지**를 그대로 production에 배포한다.
- production 배포는 GitHub environment의 required reviewers로 **사람의 승인**을 거친다.
- 인증은 서비스 계정 키 파일 없이 **Workload Identity Federation(WIF)**으로 한다.
- 앞 단계가 실패하면 뒤 단계는 실행되지 않는다(skipped). 이 성질로 "스모크 테스트가 실패하면 전환하지 않는다"를 만든다.

---

# 2부. 실습

측정에는 `scripts/watch_requests.py`를 썼다. 서비스의 `/version`에 0.2초마다 요청을 보내고, 200이 아니거나 2초를 넘기면 실패로 센다. 응답에 리비전 이름이 들어 있어서 어느 리비전이 대답했는지도 알 수 있다.

## 실습 1. Supabase 연결과 환경 분리

1. Supabase 프로젝트를 staging용과 production용으로 하나씩 준비했다. 무료 플랜은 활성 프로젝트가 2개까지라서, 다른 조직에 있던 프로젝트 하나를 일시 정지(Pause)했다.
2. SQL Editor에서 `0001_init.sql`을 실행해 테이블을 만들었다. 모든 테이블에 RLS가 켜진다.
3. 익명 로그인(Allow anonymous sign-ins)을 켰다. 브라우저마다 다른 게스트 사용자로 로그인된다.
4. Secret Manager에 환경별 secret key를 콘솔에서 직접 등록하고, 런타임 서비스 계정에 비밀값마다 읽기 권한을 주었다.

```bash
gcloud secrets add-iam-policy-binding supabase-secret-staging \
  --member "serviceAccount:<런타임 서비스 계정>" \
  --role roles/secretmanager.secretAccessor

gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars STORAGE=supabase,AUTH=supabase,SUPABASE_URL=<URL>,SUPABASE_PUBLISHABLE_KEY=<publishable key> \
  --update-secrets SUPABASE_SECRET_KEY=supabase-secret-staging:latest
```

**확인한 것**
- 메시지를 보내면 그 환경의 `messages` 테이블에만 행이 생긴다.
- 새 리비전을 배포한 뒤 새로고침해도 대화가 남는다.
- 시크릿 창에서는 다른 게스트로 시작되어 대화가 보이지 않는다 (user_id로 분리됨).

## 실습 2. 배포 중 요청 측정과 스타트업 프로브

측정 스크립트를 켠 채로 세 번 배포했다.

| 측정 | 배포 내용 | 전체 요청 | 실패 |
|---|---|---|---|
| ① 일반 배포 | 배너 문구만 바꿈 | 287 | 0 |
| ② 준비가 늦은 버전 | 시작 후 30초 동안 준비되지 않게 설정, 기본 TCP 프로브 | 273 | **75** |
| ③ 같은 버전 + `/health` 프로브 | 아래 명령 | 355 | **0** |

```bash
gcloud run services update friend-agent-staging --region us-central1 \
  --startup-probe=httpGet.path=/health,periodSeconds=5,failureThreshold=12,timeoutSeconds=2
```

②에서 배포 명령은 "성공"으로 끝났지만 사용자 요청은 75건이 실패했다. **"배포 성공"과 "사용자가 오류를 보지 않음"은 다르다.** ③에서는 새 리비전이 준비되는 30초 동안 이전 리비전이 요청을 처리했고, 배포가 30초 더 걸린 대신 실패가 없었다.

## 실습 3. 블루그린, 롤백, 카나리를 손으로 해 보기

```bash
# 새 리비전을 0%로 올리고 green 태그를 붙인다
gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars BANNER=GREEN --no-traffic --tag green

# 태그 URL로 확인한 뒤 전환
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=100

# 롤백
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-revisions <이전 리비전>=100

# 카나리
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=10
```

| 작업 | 결과 |
|---|---|
| 0% 배포 → 태그 URL 확인 → 100% 전환 | 실패 0건 |
| 이전 리비전으로 롤백 | **234건 중 13건 실패 (429)** |
| 카나리 10% → 50% → 100% | 실패 0건 |
| 롤백 뒤 새로 배포 | 새 리비전이 0%로 남음 (트래픽 고정) → `--to-latest`로 해제 |

롤백에서 실패한 원인은 되돌아간 리비전의 인스턴스가 꺼져 있었고 최대 인스턴스가 1개였기 때문이다. 첫 요청들이 콜드 스타트를 기다리는 동안 들어온 요청이 429로 거절되었다. **롤백은 준비 확인 없이 바로 옮긴다**는 이론을 숫자로 확인했다. 이 문제는 실습 5에서 해결했다.

## 실습 4. 머지 한 번으로 무중단 배포 (`deploy.yml`)

손으로 했던 블루그린 순서를 워크플로에 그대로 옮겼다.

**1단계: 0% 배포**
```yaml
- id: deploy
  uses: google-github-actions/deploy-cloudrun@v3
  with:
    service: ${{ vars.SERVICE }}
    image: ${{ env.IMAGE }}
    no_traffic: true
    tag: green
    flags: --service-account=${{ vars.RUNTIME_SA }} --startup-probe=httpGet.path=/health,periodSeconds=5,failureThreshold=12,timeoutSeconds=2
```

**2단계: 스모크 테스트**
- **원래 주소가 아니라 green 태그 URL**을 확인한다. 원래 주소로 확인하면 이전 리비전이 대답하므로 시험이 되지 않는다.
- `/health`와 `/version`이 200인지, `/version`의 `commit`이 이번 커밋과 같은지 확인한다.
- 콜드 스타트를 고려해 5초 간격으로 12번까지 재시도하고, 끝까지 실패하면 `exit 1`로 멈춘다.

**3단계: 전환**
- 전환하기 전의 리비전 이름을 "롤백할 곳"으로 로그에 남긴다.
- `--to-tags`가 아니라 **`--to-latest`**로 옮긴다. 태그로 옮기면 트래픽이 고정되어 다음 배포가 0%로 남기 때문이다. `--to-latest`는 이전 롤백으로 생긴 고정도 함께 풀어 준다.

실제 배포 로그는 아래처럼 남는다.
```
staging 리비전 friend-agent-staging-00028-how 의 이미지를 승격한다
시도 1: /health=200, /version=200, commit=3a35ea0...
스모크 테스트 통과
전환 전 트래픽을 받던 리비전(롤백할 곳): friend-agent-00019-qox
friend-agent-00021-fad 으로 100% 전환했다. 롤백하려면 friend-agent-00019-qox 으로 옮긴다
```

## 실습 5. 무중단 증명, 원클릭 롤백, 망가진 버전 시험

### 무중단 증명 (production)

main 머지 후 production 배포를 승인하기 직전에 production 주소로 측정 스크립트를 켰다.

| 전체 요청 | 실패 | 응답한 리비전 |
|---|---|---|
| 728 | 1 | 이전 리비전 386건 → 새 리비전 341건 |

실패 1건은 전환이 끝나고 53초 뒤에 난 ReadTimeout이었다. Cloud Run 요청 로그를 그 시각으로 조회하니 해당 요청이 **서버에 도착한 기록이 없었다.** 요청이 내 컴퓨터에서 서버까지 가지 못한 것이므로 네트워크 문제로 판단했다. **배포 때문에 생긴 실패는 0건**이다. 실패 시각을 배포 단계의 시각, 서버 로그와 맞춰 보는 것까지가 증명이었다.

### 원클릭 롤백 (`rollback.yml`)

Actions 탭의 Run workflow 버튼으로 실행하는 워크플로를 만들었다.

- **입력**: 환경(production / staging), 되돌아갈 리비전 이름
- **순서**
  1. 지금 리비전과 되돌아갈 리비전을 정해서 로그에 남긴다.
  2. 되돌아갈 리비전에 `rollback` 태그를 붙이고, 그 태그 URL의 `/health`를 5초 간격으로 12번까지 확인한다. 정상이 아니면 롤백하지 않는다.
  3. `--to-revisions <리비전>=100`으로 옮기고 `rollback` 태그를 지운다.
- production을 고르면 배포와 똑같이 승인을 거친다.

2단계가 실습 3의 13건 실패를 막기 위한 장치다. 트래픽을 옮기기 **전에** 확인 요청이 인스턴스를 깨운다.

```
시도 1: /health=000    ← 인스턴스가 꺼져 있어서 응답 없음
시도 2: /health=000
시도 3: /health=200    ← 확인 요청이 인스턴스를 깨움
friend-agent-staging-00028-how 정상
```

| 동작 | 버튼부터 `/version` 변경까지 | 실패 |
|---|---|---|
| 새 버전 → 이전 버전 | 44초 | 0 |
| 이전 버전 → 새 버전 (같은 버튼에 새 리비전 이름 입력) | 26초 | 0 |

손으로 롤백했을 때 13건이던 실패가 0건이 되었다.

### 망가진 버전 시험

`/version`만 항상 500을 돌려주도록 일부러 망가뜨린 코드를 staging에 머지했다. `/health`는 그대로 두었다. `/health`까지 망가뜨리면 테스트와 스타트업 프로브에서 먼저 막혀서, 스모크 테스트가 막는지 시험할 수 없기 때문이다.

| 단계 | 결과 |
|---|---|
| 테스트 | 통과 (`/version`을 검사하는 테스트가 없음) |
| 0% 배포 (스타트업 프로브) | 통과 (`/health`는 정상) |
| **스모크 테스트** | **12번 모두 `/health=200, /version=500` → 실패** |
| **전환** | **건너뜀(skipped)** |
| 같은 시간 측정 | 742건 모두 이전 리비전이 응답, **실패 0건** |

망가진 버전은 사용자에게 한 번도 가지 않았다. 또한 production은 "staging에서 100%를 받는 리비전의 이미지"를 가져가므로, staging에서 전환되지 못한 망가진 버전은 production으로도 갈 수 없다. 시험이 끝난 뒤 Revert PR로 되돌렸다.

### 측정 기록

모든 측정 결과는 저장소의 `docs/runbook.md`에 남겼다.

| 측정한 배포 | 전체 요청 | 실패 |
|---|---|---|
| production 자동 배포 | 728 | 1 (네트워크, 배포로 인한 실패 0) |
| staging 망가진 버전 | 742 | 0 |
| staging 원클릭 롤백과 되돌아가기 | 736 | 0 |

### 마지막 점검

- [x] 워크플로 파일에 비밀값이 없다
- [x] PR을 열기만 해서는 production에 배포되지 않는다
- [x] 스모크 테스트가 실패하면 전환되지 않는다
- [x] 두 번 연속 배포해도 매번 0% → 전환된다
- [x] 배포 중 실패 0건을 runbook에 기록했다
- [x] 버튼 하나로 롤백된다
- [x] 배포 계정의 역할이 처음과 같다 (`run.sourceDeveloper`, `serviceusage.serviceUsageConsumer`)
- [x] `flags`에 `--service-account`와 `--startup-probe`가 남아 있다

---

# 3부. 퀴즈와 회고

## 퀴즈

**Q1. 롤백한 다음 날 PR을 머지했는데 `/version`이 여전히 이전 리비전이다. 왜일까?**
롤백할 때 특정 리비전을 지정해서 트래픽이 고정되었기 때문이다. 고정된 상태에서는 새 리비전이 0%로 남는다. 내 워크플로는 전환 단계에서 `--to-latest`를 쓰므로 고정이 자동으로 풀린다.

**Q2. 비밀값을 환경별로 나눴는데도 staging의 문제가 production 데이터에 닿을 수 있는 이유는?**
같은 런타임 서비스 계정이 두 비밀값을 모두 읽을 수 있기 때문이다. 환경별로 서비스 계정을 나눠야 한다.

**Q3. `/health` 스타트업 프로브를 넣은 배포에서, 새 리비전이 준비되는 30초 동안 요청은 어디서 처리했나?**
이전 리비전이 처리했다. 새 리비전이 프로브를 통과하기 전에는 트래픽이 옮겨지지 않는다.

**Q4. 하루 요청이 30건인 서비스에서 "10%로 10분, 실패 0건이면 승격"이라는 기준의 문제는?**
10분 동안 새 리비전이 받는 요청은 평균 0.02건이다. 요청을 받지 않아도 실패는 0건이므로, 실패 0건이 정상이라는 근거가 되지 못한다.

**Q5. 500을 주는 버전이 Actions에서 초록색으로 배포될 수 있는 원인은?**
스모크 테스트가 새 리비전이 아니라 원래 주소를 확인했거나, 실패해도 다음 단계로 넘어가게 작성된 경우다.

## 회고

**배운 것**
- 배포 명령이 성공해도 사용자는 실패를 겪을 수 있다. 측정해 보기 전에는 알 수 없었다 (75건 실패).
- 무중단 배포의 핵심은 "새 버전을 사용자에게 보내기 전에 확인하는 것"이다. 태그 URL 덕분에 트래픽 0% 상태로 새 버전을 확인할 수 있다.
- 롤백도 배포와 똑같이 위험하다. 롤백은 준비 확인을 건너뛰기 때문에, 확인과 예열을 직접 넣어야 한다 (13건 → 0건).
- 실패가 났을 때 바로 "배포 때문"이라고 판단하지 않고, 시각과 서버 로그를 맞춰 보는 것이 중요하다.

**남은 위험과 다음 과제**
- 롤백 버튼의 리비전 칸을 비우면 "바로 전에 만든 리비전"이 선택된다. 그 리비전이 스모크 테스트에서 멈춘 망가진 리비전일 수 있으므로, 배포 로그의 "롤백할 곳" 이름을 넣어야 한다.
- `/version`을 검사하는 자동 테스트가 없어서 망가진 버전이 CI를 통과했다. 지금은 스모크 테스트가 마지막 방어선이다.
- 런타임 서비스 계정을 환경별로 나눠야 한다.
- 스모크 테스트는 `/health`와 `/version`만 본다. 답변 품질은 아직 롤백 기준에 들어 있지 않다.
- 스키마 변경 배포(확장-축소 패턴)는 아직 시험하지 않았다.
- 선택 과제로 배포 결과 알림(Discord, Slack)과 카나리 자동 승격이 남아 있다.
- 생각해 볼 것: `reminders` 테이블의 열 이름 변경을 확장-축소 3단계 PR로 나누면, 각 PR의 스모크 테스트와 롤백은 무엇을 확인해야 하는가?

---

# 부록 A. 용어 정리

## Cloud Run

| 용어 | 뜻 |
|---|---|
| Cloud Run | 컨테이너 이미지를 올리면 주소, 로드밸런서, 인스턴스 개수 조절을 대신 해 주는 Google Cloud의 서버리스 실행 환경 |
| 서비스(service) | 하나의 주소를 가진 Cloud Run 앱 단위. 이번 실습의 `friend-agent-staging`, `friend-agent` |
| 리전(region) | 서비스가 실행되는 지역. 이번 실습은 `us-central1`만 사용 |
| 리비전(revision) | 배포할 때마다 새로 생기는 "이미지 + 설정"의 묶음. 이름 예: `friend-agent-00021-fad` |
| 인스턴스(instance) | 리비전을 실제로 실행하는 컨테이너 하나. 요청이 없으면 0개로 줄어든다 |
| 최대 인스턴스(maxScale) | 한 리비전이 동시에 띄울 수 있는 인스턴스의 최대 개수. 1이면 처리할 수 있는 요청이 적어 429가 나기 쉽다 |
| 트래픽 설정(traffic) | 리비전마다 요청을 몇 %씩 보낼지 정한 값 |
| `latestRevision: true` | 트래픽 설정이 "가장 최근 리비전"을 따라가는 상태라는 표시 |
| 트래픽 고정 | 특정 리비전이나 태그에 트래픽을 지정해서, 새 리비전이 생겨도 트래픽이 옮겨지지 않는 상태 |
| 태그(tag) | 리비전에 붙이는 이름. 태그를 붙이면 그 리비전 전용 주소가 생긴다 |
| 태그 URL | `https://<태그>---<서비스 주소>` 형태로, 트래픽 비율과 상관없이 해당 리비전으로만 요청을 보내는 주소 |
| `green` 태그 | 배포 워크플로가 새 리비전에 붙이는 태그 |
| `rollback` 태그 | 롤백 워크플로가 되돌아갈 리비전을 확인할 때 잠시 붙이는 태그 |
| 스타트업 프로브(startup probe) | 새 인스턴스가 요청을 받을 준비가 되었는지 Cloud Run이 확인하는 검사 |
| TCP 프로브 | 기본 스타트업 프로브. 포트가 열렸는지만 확인한다 |
| `httpGet` 프로브 | 지정한 주소(`/health`)에 HTTP 요청을 보내 200이 오는지 확인하는 프로브 |
| `periodSeconds` | 프로브를 몇 초마다 보낼지 (이번 실습: 5초) |
| `failureThreshold` | 몇 번 실패하면 시작에 실패한 것으로 볼지 (이번 실습: 12번, 즉 최대 60초) |
| `timeoutSeconds` | 프로브 요청 하나를 몇 초까지 기다릴지 (이번 실습: 2초) |
| 헬스체크(health check) | 서비스가 정상인지 확인하는 요청. 이 서비스에서는 `/health` |
| `/health` | 앱이 준비되면 `{"status": "ok"}`를 돌려주는 주소 |
| `/version` | 지금 응답한 리비전 이름, 커밋, 환경을 돌려주는 주소. 측정과 스모크 테스트에 사용 |
| 그레이스풀 셧다운(graceful shutdown) | 인스턴스를 끄기 전에 처리 중인 요청을 마무리하는 것 |
| SIGTERM | Cloud Run이 인스턴스를 끄기 전에 보내는 종료 신호. 보낸 뒤 10초가 지나면 강제로 끈다 |
| 콜드 스타트(cold start) | 인스턴스가 0개인 리비전에 요청이 오면 인스턴스를 새로 띄우느라 첫 응답이 늦어지는 현상 |
| 예열(warm-up) | 트래픽을 옮기기 전에 요청을 보내 인스턴스를 미리 띄워 두는 것 |
| 무상태(stateless) | 데이터를 인스턴스 메모리가 아니라 외부 저장소에 두어서, 어느 인스턴스가 요청을 받아도 결과가 같은 구조 |
| 서비스 주소 | 트래픽 설정에 따라 리비전에 요청을 나눠 보내는 기본 주소 |

## 배포 방식과 운영

| 용어 | 뜻 |
|---|---|
| 무중단 배포(zero-downtime deployment) | 배포하는 동안 사용자 요청이 실패하지 않게 하는 배포 |
| 기본 배포 | 새 리비전이 준비되면 바로 100%로 옮기는 Cloud Run의 기본 동작 |
| 블루그린(blue-green) | 새 버전(green)을 0%로 올려 확인한 뒤, 이전 버전(blue)에서 한 번에 100% 옮기는 방식 |
| 카나리(canary) | 새 버전에 10%, 50%처럼 일부 요청만 보내면서 조금씩 늘리는 방식 |
| 카나리 자동 승격 | 정해 둔 숫자 기준을 통과하면 워크플로가 비율을 자동으로 올리는 것 |
| 롤백(rollback) | 트래픽을 이전 리비전으로 되돌리는 것. 이미지를 다시 빌드하지 않으므로 빠르다 |
| 롤포워드(roll forward) | 롤백한 뒤 다시 새 버전으로 트래픽을 옮기는 것 |
| 원클릭 롤백 | 버튼 하나로 실행하는 롤백. 이번 실습의 `rollback.yml` |
| 스모크 테스트(smoke test) | 배포 직후 핵심 주소가 정상으로 대답하는지 빠르게 확인하는 시험 |
| 전환(switch) | 스모크 테스트를 통과한 새 리비전으로 트래픽 100%를 옮기는 단계 |
| 승격(promote) | staging에서 확인한 이미지를 그대로 production에 배포하는 것 |
| staging | 사용자에게 공개하기 전에 확인하는 환경 |
| production | 실제 사용자가 쓰는 환경 |
| 확장-축소 패턴(expand-contract) | 스키마를 "새 열 추가 → 두 열을 함께 쓰는 버전 → 옛 열 삭제" 순서로 나눠 바꾸는 방법 |
| 스키마(schema) | 테이블과 열의 구조 |
| runbook | 운영 절차와 기록을 모아 둔 문서. 이번 실습의 `docs/runbook.md` |

## 관측 지표와 오류 코드

| 용어 | 뜻 |
|---|---|
| 오류율 | 전체 요청 중 5xx 응답의 비율 |
| 5xx | 서버 쪽 오류를 뜻하는 HTTP 응답 코드 묶음 |
| 500 Internal Server Error | 서버 코드에서 오류가 난 것. 망가진 버전 시험에서 `/version`이 돌려준 코드 |
| 503 Service Unavailable | 서버가 아직 요청을 처리할 수 없는 상태. 준비가 늦은 버전에서 발생 |
| 429 Too Many Requests | 처리할 수 있는 양보다 요청이 많아 거절된 것. 손으로 롤백할 때 발생 |
| ReadTimeout | 정해진 시간 안에 응답을 받지 못한 것. 측정 스크립트에서 2초를 넘기면 실패로 센다 |
| p50, p95, p99 | 응답 시간을 빠른 순서로 줄 세웠을 때 50%, 95%, 99% 위치의 값. p95가 1초면 95%의 요청이 1초 안에 끝났다는 뜻 |
| Cloud Monitoring | Google Cloud의 지표 조회 도구 |
| Metrics Explorer | Cloud Monitoring에서 지표를 골라 그래프로 보는 화면. `Cloud Run Revision > Request Count`를 `revision_name`으로 묶으면 리비전별 요청 수를 볼 수 있다 |
| Cloud Logging | Google Cloud의 로그 조회 도구. 요청 하나하나의 시각, 리비전, 응답 코드를 볼 수 있다 |

## Supabase와 비밀값

| 용어 | 뜻 |
|---|---|
| Supabase | PostgreSQL 데이터베이스와 로그인(Auth)을 함께 제공하는 서비스 |
| PostgreSQL | Supabase가 사용하는 관계형 데이터베이스 |
| Supabase Auth | Supabase의 로그인 기능 |
| 익명 로그인(anonymous sign-in) | 계정 없이 게스트 사용자로 로그인하는 기능. 브라우저마다 다른 사용자가 된다 |
| user_id | 로그인한 사용자를 구분하는 값. 모든 조회와 저장에 이 조건을 붙인다 |
| SQL Editor | Supabase 콘솔에서 SQL을 실행하는 화면 |
| Table Editor | Supabase 콘솔에서 테이블의 행을 보는 화면 |
| 마이그레이션(migration) | 테이블을 만들거나 바꾸는 SQL 파일. 이번 실습의 `0001_init.sql` |
| RLS(Row Level Security) | 행 단위로 접근을 막는 PostgreSQL 기능. 켜져 있고 정책이 없으면 브라우저에서 테이블을 읽을 수 없다 |
| 프로젝트 URL | Supabase 프로젝트의 주소. 공개해도 된다 |
| publishable key | 브라우저 로그인에 쓰는 공개 키 |
| secret key | RLS를 우회해 모든 데이터에 접근할 수 있는 키. 서버에서만 쓴다 |
| Rate Limits | 로그인 요청 수 제한. 기본값은 IP당 시간당 30건 |
| Pause | Supabase 프로젝트를 일시 정지하는 것. 무료 플랜의 활성 프로젝트 2개 제한을 지킬 때 사용 |
| Secret Manager | Google Cloud에서 비밀값을 보관하는 서비스 |
| 시크릿(secret) | Secret Manager에 저장한 비밀값 하나. 예: `supabase-secret-staging` |
| `secretAccessor` | 시크릿의 값을 읽을 수 있는 IAM 역할(`roles/secretmanager.secretAccessor`) |
| 환경변수(env var) | 서비스 실행 시 넘겨주는 설정값. 예: `STORAGE`, `AUTH`, `SUPABASE_URL`, `BANNER`, `COMMIT_SHA`, `ENV` |
| `SLOW_START_SECONDS` | 실습용 환경변수. 앱이 지정한 초만큼 늦게 준비되게 만든다 |
| `BANNER` | 실습용 환경변수. 화면과 `/version`에 표시할 문구 |

## 권한과 인증

| 용어 | 뜻 |
|---|---|
| IAM | Google Cloud에서 누가 무엇을 할 수 있는지 정하는 권한 체계 |
| 역할(role) | 권한의 묶음. 예: `roles/run.sourceDeveloper` |
| 서비스 계정(service account, SA) | 사람이 아닌 프로그램이 쓰는 계정 |
| 런타임 서비스 계정(`RUNTIME_SA`) | Cloud Run 서비스가 실행될 때 쓰는 계정. 시크릿을 읽는다 |
| 배포 서비스 계정(`DEPLOY_SA`) | GitHub Actions가 배포할 때 쓰는 계정. 이번 실습의 `github-deployer` |
| 서비스 계정 키 파일 | 서비스 계정의 JSON 키. 유출 위험 때문에 만들지 않는다 |
| WIF(Workload Identity Federation) | 키 파일 없이 GitHub Actions가 Google Cloud에 로그인하게 하는 방법 |
| `id-token: write` | 워크플로가 WIF 로그인에 필요한 토큰을 받을 수 있게 하는 권한 |
| 최소 권한 원칙 | 필요한 역할 하나만, 가능한 한 작은 대상(시크릿 하나, 서비스 하나)에 주는 것 |

## GitHub와 GitHub Actions

| 용어 | 뜻 |
|---|---|
| PR(Pull Request) | 브랜치의 변경을 다른 브랜치에 합치자고 요청하는 것 |
| 머지(merge) | PR의 변경을 대상 브랜치에 합치는 것 |
| Revert PR | 머지한 PR의 변경을 되돌리는 PR |
| CI(Continuous Integration) | PR마다 테스트를 자동으로 돌리는 것. 이번 실습의 `ci.yml` |
| 워크플로(workflow) | `.github/workflows/`에 있는 자동화 파일. `deploy.yml`, `rollback.yml`, `ci.yml` |
| job | 워크플로 안에서 한 컴퓨터(runner)가 실행하는 작업 묶음 |
| step | job 안의 단계 하나 |
| `uses` | 다른 사람이 만든 액션을 가져다 쓰는 줄 |
| 액션(action) | 재사용할 수 있는 step. 예: `google-github-actions/deploy-cloudrun@v3` |
| `no_traffic`, `tag`, `flags`, `env_vars` | `deploy-cloudrun` 액션의 입력값. 0% 배포, 태그 이름, 추가 gcloud 옵션, 환경변수 |
| step output | step이 다음 step에 넘기는 값. `echo "이름=값" >> "$GITHUB_OUTPUT"`으로 만들고 `steps.<id>.outputs.<이름>`으로 읽는다 |
| skipped | 앞 step이 실패해서 실행되지 않은 step의 상태 |
| environment | GitHub의 배포 환경 설정. 환경마다 변수와 승인 규칙을 따로 둔다 |
| required reviewers | environment에 배포하기 전에 승인해야 하는 사람 |
| `vars` | GitHub에 등록한 변수. 예: `vars.SERVICE`, `vars.GCP_PROJECT_ID`, `vars.WIF_PROVIDER` |
| GitHub Secrets | GitHub에 저장한 비밀값. 웹훅 URL 같은 값을 넣는다 |
| `workflow_dispatch` | Actions 탭의 Run workflow 버튼으로 워크플로를 실행하게 하는 설정 |
| `inputs` | `workflow_dispatch` 버튼을 누를 때 입력받는 값. 이번 실습의 `environment`, `revision` |
| Artifact Registry | Google Cloud의 컨테이너 이미지 저장소 |
| 이미지 digest | 이미지 내용으로 만든 고유 값(`sha256:...`). 같은 이미지를 정확히 가리킬 때 쓴다 |
| 커밋 SHA | 커밋을 구분하는 값. `/version`의 `commit`에 표시된다 |
| jq | JSON에서 원하는 값을 뽑는 명령줄 도구 |

---

# 부록 B. 명령어 모음

## 시작 상태 확인

```bash
gcloud config list                                   # 지금 로그인한 계정과 프로젝트
gcloud run services list --region us-central1        # 서비스 목록
gh variable list                                     # GCP_PROJECT_ID, WIF_PROVIDER, DEPLOY_SA, RUNTIME_SA, AR_REPO
git branch -r                                        # 원격 브랜치 (staging 이 있는지)
ls .github/workflows                                 # ci.yml, deploy.yml
grep -n -e "docker build" -e "image:" .github/workflows/deploy.yml
```

## Supabase와 시크릿 연결

```bash
# 런타임 서비스 계정에 시크릿 하나씩 읽기 권한 주기
gcloud secrets add-iam-policy-binding supabase-secret-staging \
  --member "serviceAccount:<런타임 서비스 계정>" \
  --role roles/secretmanager.secretAccessor
gcloud secrets add-iam-policy-binding supabase-secret-production \
  --member "serviceAccount:<런타임 서비스 계정>" \
  --role roles/secretmanager.secretAccessor

# staging 서비스에 Supabase 연결
gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars STORAGE=supabase,AUTH=supabase,SUPABASE_URL=<URL>,SUPABASE_PUBLISHABLE_KEY=<publishable key> \
  --update-secrets SUPABASE_SECRET_KEY=supabase-secret-staging:latest

# production 은 서비스 이름 friend-agent, 시크릿 supabase-secret-production 으로 같은 명령

# 새 리비전을 만들어 대화가 남는지 확인
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars BANNER=저장확인
```

## 측정과 스타트업 프로브

```bash
# 측정 (첫 번째 터미널)
python scripts/watch_requests.py https://<서비스 주소> --seconds 150

# ① 기본 배포 (두 번째 터미널)
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars BANNER=측정1

# ② 준비가 늦은 버전
gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars SLOW_START_SECONDS=30,BANNER=측정2

# ③ /health 스타트업 프로브
gcloud run services update friend-agent-staging --region us-central1 \
  --startup-probe=httpGet.path=/health,periodSeconds=5,failureThreshold=12,timeoutSeconds=2 \
  --update-env-vars BANNER=측정3

# 실습용 환경변수 정리
gcloud run services update friend-agent-staging --region us-central1 --remove-env-vars SLOW_START_SECONDS,BANNER
```

## 트래픽 확인과 이동

```bash
# 리비전별 트래픽 확인 (latestRevision: true 가 있는지 본다)
gcloud run services describe friend-agent-staging --region us-central1 --format "yaml(status.traffic)"

# 전체 정보를 JSON 으로 (워크플로에서 jq 로 값을 뽑을 때)
gcloud run services describe friend-agent-staging --region us-central1 --format json

# 리비전 목록 (최신순)
gcloud run revisions list --service friend-agent-staging --region us-central1 --sort-by "~metadata.creationTimestamp"

# 0% 배포 + green 태그
gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars "BANNER=GREEN" --no-traffic --tag green

# 블루그린 전환
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=100

# 롤백
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-revisions <이전 리비전>=100

# 카나리
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=10
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=50
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=100

# 트래픽 고정 확인
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars BANNER=고정확인
gcloud run services describe friend-agent-staging --region us-central1 --format "yaml(status.traffic)"

# 고정 해제, 태그 정리, 환경변수 정리
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-latest
gcloud run services update-traffic friend-agent-staging --region us-central1 --remove-tags green
gcloud run services update friend-agent-staging --region us-central1 --remove-env-vars BANNER

# 리비전에 태그만 붙이기 (트래픽은 그대로)
gcloud run services update-traffic friend-agent-staging --region us-central1 --update-tags rollback=<리비전>
```

## 워크플로 안에서 쓴 명령

```bash
# 태그 URL 과 리비전 이름 뽑기
gcloud run services describe "$SERVICE" --region us-central1 --format json > svc.json
TAG_URL=$(jq -r '.status.traffic[] | select(.tag=="green") | .url' svc.json)
NEW_REV=$(jq -r '.status.traffic[] | select(.tag=="green") | .revisionName' svc.json)

# 지금 트래픽을 가장 많이 받는 리비전 (롤백할 곳)
PREV_REV=$(jq -r '.status.traffic | max_by(.percent // 0) | .revisionName' svc.json)

# 가장 최근에 준비된 리비전
LATEST_REV=$(jq -r '.status.latestReadyRevisionName' svc.json)

# 스모크 테스트: 응답 코드와 커밋 확인
curl -s -o /dev/null -w '%{http_code}' "$TAG_URL/health"
curl -s "$TAG_URL/version" | jq -r .commit

# 다음 step 으로 값 넘기기
echo "revision=$NEW_REV" >> "$GITHUB_OUTPUT"

# 전환
gcloud run services update-traffic "$SERVICE" --region us-central1 --to-latest
```

## 롤백 워크플로 실행

```bash
# Actions 탭의 Run workflow 버튼과 같은 동작
gh workflow run rollback.yml --ref main -f environment=staging -f revision=<되돌아갈 리비전>

# 다시 새 버전으로 (롤포워드)
gh workflow run rollback.yml --ref main -f environment=staging -f revision=<새 리비전>
```

## 로그와 권한 점검

```bash
# 특정 시각의 요청 로그 (실패 원인 확인)
gcloud logging read 'resource.type=cloud_run_revision AND resource.labels.service_name=friend-agent AND timestamp>="2026-12-09T08:07:24Z" AND timestamp<="2026-12-09T08:07:31Z"' \
  --format "value(timestamp,resource.labels.revision_name,httpRequest.status,httpRequest.latency)"

# 배포 서비스 계정의 역할 확인 (처음 기록과 비교)
gcloud projects get-iam-policy <PROJECT_ID> --flatten "bindings[].members" \
  --filter "bindings.members:github-deployer@" --format "value(bindings.role)"
```

## Git과 GitHub CLI

```bash
git switch -c <작업 브랜치> origin/staging           # staging 에서 작업 브랜치 만들기
git add <파일> && git commit -m "<메시지>"
git push -u origin <작업 브랜치>

gh pr create --base staging --head <작업 브랜치> --title "<제목>" --body-file <본문 파일>
gh pr create --base main --head staging --title "<제목>"   # staging → main
gh pr checks <번호> --watch                          # CI 결과 기다리기
gh pr merge <번호> --merge
gh pr revert <번호>                                  # 머지한 PR 되돌리기 (Revert PR)

gh run list --workflow deploy.yml                    # 배포 실행 목록
gh run watch <실행 번호>                             # 끝날 때까지 보기
gh run view <실행 번호> --log                        # 전체 로그
```

## Supabase SQL

```sql
-- supabase/migrations/0001_init.sql 의 형태
create table if not exists messages ( ... );
create index if not exists ... ;
alter table messages enable row level security;
-- 테이블: characters, user_settings, messages, summaries, memories, reminders
-- 공개 RLS 정책은 만들지 않는다
```

---

# 부록 C. 참고 문서

- `google-github-actions/deploy-cloudrun`: 액션의 입력값과 출력값
- GitHub Actions "Setting an output parameter": step 사이에 값 넘기기
- GitHub Actions "Passing information between jobs": job 사이에 값 넘기기
- GitHub Actions `workflow_dispatch`, "Manually running a workflow": 버튼 실행과 입력 칸
- Cloud Run 문서: 트래픽 관리, 태그, 스타트업 프로브, 컨테이너 종료(SIGTERM)
