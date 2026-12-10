---
layout: post
title: "[모듈 정리] Google Cloud에 처음 배포하기: 이론, 개념, 용어, 실습 한 번에 보기"
date: 2026-12-10 00:00:01 +0900
categories: [일지]
tags: [정리, 클라우드, 배포, 보안]
---

> 범위: AI 서비스 인 프로덕션 2번 노드 "Google Cloud에 처음 배포하기" (1강 들어가며 ~ 8강 정리와 회고)
>
> 실습 대상: 연습용 `hello` 앱 → AI 친구 에이전트 서비스(`friend-agent`, Cloud Run `us-central1`)
>
> 그날 일지: [11/30: Cloud Run 첫 배포, 배포 명령 하나가 하는 일과 키를 숨기는 법]({{ site.baseurl }}{% post_url 2026-11-30-day-51 %}) · 모듈 전체: [AI 서비스 인 프로덕션 모듈 총정리]({{ site.baseurl }}{% post_url 2026-12-10-production-summary %})

## 들어가며

11/30 일지는 실습하면서 막힌 곳 위주로 적었다. 이번 글은 교안을 처음부터 다시 읽고 이 노드 하나만 **이론 → 개념 → 용어 → 실습** 순서로 다시 정리했다.

1. **1부 이론**: 왜 Vercel이 아니라 Cloud Run인지, Google Cloud는 어떻게 생겼는지, 배포 명령 하나가 무슨 일을 하는지, 키는 어떻게 숨기는지.
2. **2부 핵심 개념 정리**: 이론을 한 문단씩 압축한 것.
3. **3부 용어 정리**: 분야별 표.
4. **4부 실습 정리**: 순서대로 다시 따라 할 수 있게 명령과 확인 방법을 적었다.
5. **5부 복습 질문과 남은 빈칸**.

### 이 노드가 푸는 문제

동료가 "나도 써 보게 주소 좀 줘"라고 해도 줄 주소가 없다. 에이전트 서비스는 내 컴퓨터(로컬 환경)에서만 돌고 컴퓨터를 끄면 멈춘다. 게다가 에이전트 서비스에는 일반 웹 페이지에 없는 과제가 세 가지 더 있다.

| 과제 | 내용 | 이 노드에서 다루는가 |
|---|---|---|
| 키 숨기기 | LLM 제공사가 발급한 API 키가 밖에 드러나면 안 된다 | **다룬다** (Secret Manager) |
| 느린 응답 | 메시지 하나에 LLM API를 여러 번 부르느라 답이 늦다 | 다음 노드 (요청 타임아웃) |
| 요청당 비용 | 메시지가 들어올 때마다 LLM 제공사에 돈을 낸다 | 다음 노드 (인스턴스 수, 사용 한도) |

이 노드의 목표는 **Google Cloud를 처음부터 준비하고, 에이전트 서비스를 Cloud Run에 올려 첫 공개 주소를 만들고, LLM API 키를 Secret Manager에 두는 것**까지다.

---

# 1부. 이론

## 1. Vercel과 서버리스 컨테이너는 무엇이 다른가

### 서비스가 실행되려면 필요한 세 층

| 층 | 내용 | 예 |
|---|---|---|
| 코드 | 프론트엔드(브라우저에서 보는 화면) + 백엔드(요청을 처리하는 서버 쪽 코드) | `main.py` |
| 런타임과 의존성 | 코드를 실행하는 언어 버전과, 코드가 가져다 쓰는 라이브러리 | Python 3.13, FastAPI |
| 시스템 패키지 | 운영체제에 직접 설치하는 프로그램 | 문서 변환, 이미지 처리 프로그램 |

### 누가 무엇을 준비하는가

| 구분 | Vercel | 서버리스 컨테이너 (Cloud Run) |
|---|---|---|
| 내가 올리는 것 | 코드 | 코드 + 런타임과 의존성 + 시스템 패키지 = **컨테이너 이미지** |
| 플랫폼이 해 주는 것 | 런타임·의존성 준비, 주소 발급, 빠른 전송, PR마다 미리보기 주소 | 이미지 실행, 요청 수에 따라 인스턴스 수 조절(0개까지), 주소 발급 |
| 요청 하나의 처리 시간 | 무료(Hobby) 플랜 최대 5분, 비상업용 | 기본 5분, **최대 60분**까지 설정 가능 |
| 잘 맞는 것 | 웹 화면, 가벼운 API | AI·에이전트 서버, 오래 걸리는 작업, 다른 클라우드로 옮기기 |

(수치는 2026년 10월 기준이다.)

- **공통점: 둘 다 서버리스다.** 요청량에 맞춰 서버를 켜고 끄고 늘리고 줄이는 **오토스케일링**을 플랫폼이 맡고, 요청이 없으면 서버가 0개로 줄어 실행 요금이 나가지 않는다(**스케일 투 제로**).
- **서버 관리에서는 차이가 없다. 두 방식은 런타임과 의존성을 누가 정하느냐에서 갈린다.** Vercel은 코드만 받고 나머지는 Vercel이 준비한 것을 쓴다. 서버리스 컨테이너는 세 층을 이미지 하나로 묶어 받고 그대로 실행한다. 그래서 같은 이미지를 AWS, Azure에서도 똑같이 실행할 수 있다.
- 대신 런타임과 의존성을 내가 정하므로 **이미지에 빠진 것이 있으면 원인 찾기도 내 몫**이다.

### AI 서비스에 이 차이가 중요한 이유: 시간과 도구

- **시간**: 여러 문서를 읽고 정리하는 에이전트 작업은 5분을 넘기기 쉽다. 요청 타임아웃을 넘으면 요청이 끊기고 오류가 난다. 60분을 넘는 작업은 요청-응답이 아니라 따로 실행하는 **작업(Job)** 방식으로 처리한다.
- **도구**: PDF 변환처럼 플랫폼이 준비해 두지 않은 시스템 패키지가 필요할 때가 많다. 컨테이너는 이것을 이미지에 직접 담을 수 있다.

교안의 예시 작업 길이로 보면 감이 온다.

| 작업 | 걸리는 시간 | Vercel 무료 플랜 | Cloud Run |
|---|---|---|---|
| 웹 페이지 보여 주기 | 0.2초 | 가능 | 가능 |
| AI 답변 하나 | 약 20초 | 가능 | 가능 |
| 긴 문서 요약 | 약 3분 | 가능 | 가능 |
| 에이전트 리서치 | 약 12분 | **불가** (5분 초과) | 타임아웃을 늘리면 가능 |
| 대량 데이터 처리 | 약 75분 | 불가 | 불가 → Job으로 |

### 어떤 방식을 고를까

| 내 서비스가 이렇다면 | 어울리는 방식 |
|---|---|
| 웹 화면 중심이고 서버에서 오래 걸리는 처리가 거의 없다 | Vercel |
| 요청 하나가 5분 넘게 걸릴 수 있다 | 서버리스 컨테이너 |
| 무거운 AI 라이브러리, 모델 파일, 특별한 시스템 프로그램이 필요하다 | 서버리스 컨테이너 |
| 회사 클라우드의 DB·권한 관리와 함께 쓰거나 나중에 옮길 수 있다 | 서버리스 컨테이너 |
| 돈을 받는 서비스인데 무료 플랜으로 운영하고 싶다 | Vercel 무료 플랜은 비상업용이라 안 된다 |

실무에서는 **프론트엔드는 Vercel, 백엔드만 컨테이너**로 올리는 구성도 아주 흔하다. 에이전트 서비스는 프론트엔드가 FastAPI가 돌려주는 페이지 한 장뿐이라 Cloud Run 서비스 하나로 합쳐 올렸다.

> 이 과정에서 Cloud Run을 쓰는 이유는 Vercel보다 나아서가 아니다. Vercel은 빌드부터 서버 수 조절까지 알아서 하는 대신 그 과정을 보여 주지 않는다. Cloud Run에서는 **이미지, 리비전, 인스턴스, 트래픽, 서비스 계정, 로그**를 하나씩 직접 다루게 된다. 이 개념은 AWS, Azure, 회사 서버에도 거의 같은 이름으로 있다.

## 2. Google Cloud는 바깥에서 안쪽으로 읽는다

Google Cloud는 **클라우드** 서비스다. 이 서비스로 Google 데이터센터의 컴퓨터, 저장 공간, 네트워크를 필요한 만큼 빌려 쓰고 쓴 만큼 요금을 낸다. AWS, Azure와 같은 종류다.

```text
Google 계정 (로그인하는 사람)
 └─ 결제 계정 (카드가 연결된 곳, 요금이 여기서 나간다)
     └─ 프로젝트 (서비스·이미지·시크릿을 실제로 만드는 곳, 결제 계정 하나가 연결됨)
         ├─ API 사용 설정 (켜지 않은 서비스는 명령을 보내도 거절된다)
         └─ 리전 (서비스가 실제로 실행되는 데이터센터 위치, 이 과정은 us-central1)
```

- **프로젝트를 지우면 그 안의 것이 함께 지워진다.** 그래서 실습은 프로젝트 하나에 모아 두면 끝난 뒤 정리하기 쉽다.
- **리전**: 이 과정은 모든 실습을 미국 중부 `us-central1`에 모은다. Cloud Run 요금이 가장 낮은 등급이고 결과를 한곳에서 찾을 수 있어서다. Cloud Run 서비스와 이미지 저장소는 리전에 속하지만 **시크릿은 리전에 속하지 않고 프로젝트에 바로 속한다.**

### 프로젝트의 세 가지 이름

| 이름 | 바꿀 수 있나 | 쓰는 곳 |
|---|---|---|
| 프로젝트 이름 | 언제든 | 화면에 보이는 이름 |
| **프로젝트 ID** | 만든 뒤 못 바꿈, 전 세계에서 하나 | **명령에 들어가는 값** |
| 프로젝트 번호 | 자동으로 붙는 숫자 | 권한 설정에서 가끔 (기본 서비스 계정 이름에 들어감) |

> 이름을 `friend-agent-course`로 만들었는데 ID가 `friend-agent-course-471203`이 됐다면, 명령에 넣는 값은 뒤쪽 ID다.

### 같은 프로젝트를 다루는 세 가지 방법

| 방법 | 무엇인가 | 이 노드에서 쓰는 곳 |
|---|---|---|
| 콘솔 | 브라우저 화면 | 결과 확인, 결제, **시크릿 값 입력** |
| gcloud CLI | 내 컴퓨터 터미널의 명령. 코딩 에이전트도 이걸 쓴다 | 나머지 작업 전부 |
| Cloud Shell | 콘솔 안의 터미널. gcloud가 이미 설치돼 있다 | 설치가 막힐 때 |

### 이 노드에서 쓰는 서비스

| 서비스 | 하는 일 |
|---|---|
| Cloud Run | 컨테이너 이미지를 받아 실행하고 공개 주소를 붙인다 |
| Cloud Build | 코드를 받아 컨테이너 이미지를 만든다 |
| Artifact Registry | 만들어진 이미지를 보관한다 |
| Secret Manager | API 키 같은 시크릿을 보관한다 (콘솔 표기 "보안 비밀") |
| IAM | 누가 무엇을 할 수 있는지 권한을 정한다 |
| Cloud Logging | 서비스가 남긴 로그를 모아 보여 준다 |

### 무료 체험 (2026년 10월 기준)

- 처음 가입하면 **90일 동안 쓸 수 있는 300달러 크레딧**을 받는다.
- 기간이 끝나거나 크레딧을 다 써도 **직접 유료로 바꾸지 않으면 자동 결제되지 않는다.** 대신 서비스가 멈추고 **30일 안에 유료로 바꾸지 않으면 지워진다.**
- 예전에 Google Cloud, Maps Platform, Firebase에 돈을 낸 계정은 받을 수 없다.
- 카드를 넣으면 본인 확인용으로 0~1달러가 잠깐 잡혔다가 풀린다.
- 결제 정보는 본인이 직접 넣는 단계라 명령이나 코딩 에이전트로 하지 않는다.

## 3. 배포 명령 하나가 하는 일

`gcloud run deploy --source .` 한 줄이 코드를 받아 이미지를 만들고 실행하고 주소를 붙이는 일까지 다 한다. 코딩 에이전트에게 배포를 맡겨도 이 명령을 실행한다.

```text
코드 ─▶ 빌드 ─▶ 컨테이너 이미지 ─▶ 리비전 ─▶ 인스턴스 ─▶ 서비스 URL
로컬    Cloud Build   Artifact Registry   Cloud Run     Cloud Run이
GitHub  (buildpacks)  (cloud-run-source-deploy)          자동 관리
```

| 단계 | 하는 일 | 콘솔에서 찾는 곳 |
|---|---|---|
| 빌드 | 코드에 실행 환경과 라이브러리를 더해 실행 가능한 형태로 묶는다 | Cloud Build > 기록 |
| 컨테이너 이미지 | 빌드 결과물. 같은 이미지로 인스턴스를 여러 개 띄울 수 있다 | Artifact Registry > cloud-run-source-deploy |
| 리비전 | 배포할 때마다 남는 버전. 이전 리비전으로 되돌릴 수 있다 | Cloud Run > 서비스 > 업데이트 기록 탭 |
| 인스턴스 | 실제로 요청을 처리하는 실행 중인 컨테이너 | 모니터링 가능성 > 측정항목 > 컨테이너 인스턴스 수 |
| 요청 로그 | 들어온 요청과 앱이 남긴 메시지 | 모니터링 가능성 > 로그 |

### buildpacks: Dockerfile 없이 이미지를 만드는 도구

빌드는 Cloud Build가 맡는다. 폴더 안 파일을 보고 Python 앱이라는 걸 알아낸 뒤 Python과 라이브러리를 설치해 이미지로 묶는다. 무엇을 설치할지 자동으로 정하는 이 도구가 **buildpacks**다.

- **Python 버전과 라이브러리 목록은 내가 파일로 적고** 그 파일을 읽어 설치하는 일은 buildpacks가 한다.
- 파일 이름이나 위치가 틀리면 buildpacks가 파일을 못 찾아서 라이브러리가 빠지거나 내가 정하지 않은 Python 버전으로 이미지가 만들어진다.
- 이미지 내용을 **Dockerfile**로 직접 정하는 방법은 6번 노드에서 다룬다.

### 리비전은 "이미지 + 설정"의 기록

리비전에는 어떤 이미지를 쓸지와 함께 **환경변수, 요청 타임아웃, 인스턴스 수 같은 설정**이 기록된다. 그래서 코드를 하나도 안 바꾸고 설정만 바꿔도 **새 리비전이 생긴다.**

### 인스턴스 수가 바뀌는 규칙

| 상황 | 일어나는 일 |
|---|---|
| 한동안 요청이 없음 | 인스턴스 0개(스케일 투 제로), 실행 요금 0 |
| 0개일 때 첫 요청 | 인스턴스가 켜질 때까지 기다린다 → **콜드 스타트** |
| 요청이 몰림 | 인스턴스 하나가 동시에 **80개**(동시성 기본값)를 처리하고, 넘으면 인스턴스가 늘어난다. 설정이 없으면 **기본 상한 100개** (리전 할당량에 따라 더 작을 수 있다) |

최대 인스턴스 수를 정해 두면 요금이 갑자기 늘어나는 것을 막을 수 있다. 이건 다음 노드에서 건다.

> AWS ECS Express Mode·Fargate, Azure Container Apps, Cloudflare Containers도 같은 구성이라 이 다섯 단계는 다른 클라우드에서도 그대로 찾을 수 있다.

## 4. 실행 전 판단 기준: 명령이 무엇을 만들고, 바꾸고, 지우고, 공개하는가

직접 치든 에이전트가 제안하든 실행하기 전에 그 명령이 **무엇을 만들고 바꾸고 지우고 공개하는지** 읽는다. 템플릿 저장소의 `CLAUDE.md`(에이전트에게 주는 규칙)와 `.claude/settings.json`(에이전트가 실행할 수 있는 명령)이 그대로 이 점검 목록이 된다.

| 묶음 | 명령 | 이유와 확인할 것 |
|---|---|---|
| **실행하지 않음** | 서비스 계정 키 파일 만들기 `iam service-accounts keys create` | 파일이 유출되면 누구나 그 계정으로 행동한다 |
| | Owner·Editor 역할 주기 `--role=roles/editor` | 오류와 상관없는 권한까지 함께 준다 |
| | 프로젝트 삭제 `projects delete` | 모든 서비스와 데이터가 함께 사라진다 |
| **확인 후 판단** | 공개 설정 `--allow-unauthenticated` | 요청마다 LLM 비용이 드는 서비스인가? |
| | 삭제 `run services delete hello` | 지우는 대상의 이름과 리전이 맞는가? |
| | 권한 주기 `add-iam-policy-binding` | 역할이 좁은가? 대상이 프로젝트 전체인가, 하나인가? |
| **실행** | 조회 `gcloud config list` | 아무것도 바꾸지 않는다 |
| | 정해 둔 대로 배포 `run deploy hello --source .` | 정해 둔 이름, 리전과 같은가? |
| | 설정 하나 바꾸기 `--max-instances=2` | 바꾸려던 설정 하나만 바꾸는가? |

- 첫 번째 묶음은 **문제를 빨리 해결해 주지만 피해 범위가 커지는 손쉬운 방법**이라 검색 결과나 에이전트가 오히려 잘 내놓는 명령이다.
- 권한 오류가 나면 Editor를 주지 말고 **오류 메시지에 나온 작업에 필요한 역할 하나만** 준다. 이것이 **최소 권한 원칙**이다.
- `--allow-unauthenticated`는 LLM을 부르지 않는 hello 앱에는 문제가 없다. 하지만 요청마다 돈이 드는 에이전트 서비스라면 인스턴스 수와 사용 한도를 함께 걸어야 한다.

## 5. 다시 배포하고 롤백하기

- 다시 배포하면 새 리비전이 트래픽 100%를 받고 **이전 리비전은 지워지지 않고 0%로 남는다.** 서비스 URL은 그대로다.
- 새 버전에 문제가 생기면 코드를 고쳐 다시 빌드하지 않고 **트래픽만 이전 리비전으로 옮긴다.** 이것이 **롤백**이다.
- `update-traffic --to-revisions <이름>=비율`로 옮기고 `--to-latest`로 "앞으로는 최신 리비전이 트래픽을 받는다"로 돌려놓는다.
- **트래픽을 특정 리비전에 고정해 두면 다음 배포가 트래픽을 받지 않는다.** 롤백이나 실험이 끝나면 반드시 `--to-latest`로 푼다.
- **트래픽 분할**: 리비전 사이에 비율을 나눠 보낸다. 요청마다 Cloud Run이 따로 정하므로 결과가 섞여 나오고 정확히 반반이 아니어도 정상이다.
- **카나리 배포**: 새 버전을 일부 사용자에게만 먼저 보여 주고 문제가 없으면 비율을 늘리는 방식이다. 트래픽 분할로 만든다.

## 6. 로컬에서 먼저 실행하는 이유와 `.env`가 가는 길

배포 전에 로컬에서 먼저 돌려 보면 나중에 서버에서 문제가 생겼을 때 **코드 문제인지 배포 환경 문제인지 가르기 쉽다.** 로컬에서 잘 돌던 것이 서버에서만 안 되면 둘의 차이만 찾으면 된다.

에이전트 서비스는 시작할 때 환경변수에서 `LLM_API_KEY`(키)와 `LLM_PROVIDER`(제공사: `fake`, `openai`, `gemini`)를 읽는다. 로컬에서는 저장소 루트의 `.env`에 적어 둔다.

```text
.env
 ├─ .gitignore 에 있음   → Git이 무시 → 저장소에 안 올라간다
 └─ .gcloudignore 에 있음 → 소스 배포가 뺀다 → Cloud Run에도 안 올라간다
```

**`.env`의 키는 로컬에만 있다.** 그래서 서버에는 키를 따로 전달해야 한다.

## 7. 첫 배포는 왜 실패했고, 원인은 어디에 있었나

`.env` 없이 `friend-agent`를 배포하면 **빌드는 성공**하는데 마지막에 실패한다. Cloud Run 안에서는 이런 순서로 일이 일어났다.

| 순서 | 일어난 일 | 어디에 보이나 |
|---|---|---|
| 1 | 빌드 성공, 이미지 저장 | |
| 2 | 새 리비전으로 인스턴스 시작 | |
| 3 | 앱이 키를 확인했는데 `LLM_API_KEY`가 없음 | **로그** |
| 4 | 오류 로그를 남기고 스스로 종료 | **로그** |
| 5 | 포트에 응답하는 프로그램이 없어 Cloud Run이 시작 실패로 판단 | **터미널** |

```text
# 터미널 (결과)
ERROR: Revision 'friend-agent-00001-xxx' is not ready ...
The user-provided container failed to start and listen on the port defined provided by the PORT=8080 ...

# Cloud Run 로그 (원인)
ERROR LLM_API_KEY 환경변수가 없어 앱을 시작하지 않습니다.
```

- 터미널에는 5번만 보여서 이것만 읽으면 멀쩡한 포트 설정을 고치게 된다. **앱이 스스로 꺼진 것이 원인이고 포트 문제는 그 결과로 나타났다.**
- 키가 없을 때 앱이 **일부러** 꺼지게 만든 이유: 오류를 돌려주는 서비스가 사용자에게 열리기 전에 배포 단계에서 바로 실패하고 **트래픽이 새 리비전으로 넘어가지 않기** 때문이다. 이전 리비전이 있으면 그 리비전이 계속 트래픽을 받는다.
- 에이전트에게 원인을 물을 때는 **"로그를 근거로"와 "아직 고치지 마"**를 함께 넣는다.

## 8. 서버에 키를 전달하는 두 가지 방법

앱은 두 방법 모두 똑같이 `LLM_API_KEY` 환경변수를 읽는다. 두 방법은 **키 값이 어디에 기록되느냐**가 다르다.

| 키 값이 남는 곳 | 일반 환경변수 `--update-env-vars LLM_API_KEY=<값>` | Secret Manager 참조 `--update-secrets` |
|---|---|---|
| 서비스 설정 화면 | 키 값이 그대로 보인다 | `llm-api-key:latest` (이름만) |
| 리비전 기록 | 리비전을 지울 때까지 남는다. 키를 바꿔도 이전 리비전마다 예전 키가 남는다 | 이름만 남는다 |
| 명령 기록, 에이전트 대화 기록 | 배포 명령에 키 값이 들어간다 | 이름만 다룬다. 값은 콘솔에서 직접 입력 |
| 키를 읽을 수 있는 대상 | 프로젝트를 볼 수 있는 모든 사람 | 읽기 권한을 받은 서비스 계정 |

Secret Manager에서 키가 앱까지 가는 길은 이렇다.

```text
Secret Manager (llm-api-key)
  → 런타임 서비스 계정이 읽기 권한으로 읽음
  → 인스턴스가 시작할 때 Cloud Run이 값을 가져와 환경변수로 넣어 줌
  → 앱은 로컬과 똑같이 LLM_API_KEY 를 읽음
```

- **키 값 입력은 콘솔에서 직접** 한다. 명령이나 에이전트로 넣으면 다시 명령 기록, 대화 기록에 남는다.
- 서비스가 실행되는 동안 쓰는 계정이 **런타임 서비스 계정**이다. 에이전트 서비스는 기본 서비스 계정(`<프로젝트 번호>-compute@developer.gserviceaccount.com`)을 쓴다. hello 배포 전에 빌드 권한을 준 그 계정이다.
- 권한은 이 계정이 **`llm-api-key` 하나만** 읽을 수 있게 준다.
- 설정만 바꾸는 일이라 다시 빌드하는 `deploy` 대신 **`services update`**를 쓴다.

### 키 교체(키 로테이션)

- 같은 시크릿 이름에 **새 버전**을 추가한다.
- 서비스가 `latest`를 참조해도 **이미 실행 중인 인스턴스는 시작할 때 읽은 값을 계속 쓴다.** 그래서 `update`를 다시 실행해 새 리비전을 띄워야 새 키가 적용된다.
- 새 키로 답이 오는 걸 확인한 **뒤에** 예전 버전을 사용 중지하면 교체 중에도 서비스가 멈추지 않는다.
- 공식 문서는 `latest` 대신 **버전 번호로 고정**하기를 권한다. 고정했다면 교체할 때 `llm-api-key:2`처럼 번호를 바꿔 새 리비전을 띄운다.

### 남은 한계

읽기 권한은 기본 서비스 계정에 줬다. 이 계정은 프로젝트의 다른 서비스도 함께 쓰므로 **같은 계정으로 도는 다른 서비스도 이 시크릿을 읽을 수 있다.** 실제로 다음 날 다른 앱을 같은 프로젝트에 배포했을 때 권한을 따로 주지 않았는데도 키를 바로 읽었다.

---

# 2부. 핵심 개념 정리

**서버리스 컨테이너**
: 코드, 런타임과 의존성, 시스템 패키지를 컨테이너 이미지 하나로 묶어 올리는 방식이다. 플랫폼이 이 이미지를 실행하고 인스턴스 수를 조절해 준다. 요청 타임아웃을 최대 60분까지 늘릴 수 있고 필요한 시스템 프로그램을 이미지에 넣을 수 있어서 AI·에이전트 서버에 맞는다.

**Vercel과의 차이**
: 둘 다 서버리스(오토스케일링, 스케일 투 제로)다. Vercel은 런타임과 의존성을 플랫폼이 정하고 서버리스 컨테이너는 내가 정한다. Vercel 무료 플랜은 요청당 최대 5분, 비상업용이다.

**계정 → 결제 계정 → 프로젝트 → 리전**
: Google 계정(로그인) 안에 결제 계정(요금)이 있고, 결제 계정에 연결된 프로젝트 안에서 API를 켜고 리전에 서비스를 만든다. **프로젝트 ID**는 전 세계에서 고유하고 바꿀 수 없다. 명령에는 이 ID를 쓰고 콘솔에서는 항상 선택된 프로젝트부터 확인한다.

**소스 배포 파이프라인**
: `gcloud run deploy --source .`가 코드 → 빌드(Cloud Build + buildpacks) → 이미지(Artifact Registry) → 리비전 → 인스턴스 → 서비스 URL을 한 번에 만든다. 각 단계는 콘솔의 다른 화면에서 확인한다.

**buildpacks**
: 폴더 안 파일을 보고 언어를 알아내 런타임과 라이브러리를 자동으로 설치해 이미지로 묶는 도구다. `requirements.txt`, `Procfile`, `.python-version`의 이름과 위치가 맞아야 의도대로 동작한다.

**리비전과 트래픽**
: 리비전은 이미지와 설정(환경변수, 타임아웃, 인스턴스 수)을 함께 기록한 배포 버전이라 설정만 바꿔도 새 리비전이 생긴다. `update-traffic`으로 롤백, 트래픽 분할, 카나리 배포를 하고 끝나면 `--to-latest`로 돌려놓는다.

**인스턴스, 동시성, 콜드 스타트**
: 인스턴스는 요청을 처리하는 실행 중인 컨테이너로, 0개부터 기본 상한 100개까지 자동으로 조절된다. 인스턴스 하나의 동시성은 기본 80이다. 0개일 때 첫 요청이 오면 켜질 때까지 기다리는 콜드 스타트가 생긴다.

**최소 권한 원칙**
: 작업에 꼭 필요한 역할 하나만, 가능한 한 좁은 대상에 준다. 이 노드에서는 빌드에 `roles/run.builder`(프로젝트), 시크릿 읽기에 `roles/secretmanager.secretAccessor`(시크릿 하나)를 줬고, Editor/Owner와 서비스 계정 키 파일은 쓰지 않았다.

**실행 전 판단 기준**
: 명령이 무엇을 만들고 바꾸고 지우고 공개하는지 읽고 "실행하지 않음 / 확인 후 판단 / 실행" 세 묶음으로 거른다.

**`.env`와 ignore 파일**
: `.env`는 로컬 전용 환경변수 파일이다. `.gitignore`와 `.gcloudignore` 모두에 들어 있어 저장소에도 Cloud Run에도 가지 않는다. 그래서 서버에는 키를 따로 전달해야 한다.

**Secret Manager 참조**
: 키 값을 한 곳에만 두고 서비스에는 이름(`llm-api-key:latest`)만 기록한다. 인스턴스가 시작할 때 Cloud Run이 값을 환경변수로 넣어 준다. 리비전 설정, 명령 기록, 대화 기록에 값이 남지 않는다. 읽기 권한은 시크릿마다 정하고 교체는 새 버전을 추가해서 한다.

**로그로 원인 찾기**
: 터미널 메시지는 결과(포트 리슨 실패)만 보여 주고 로그는 원인(`LLM_API_KEY` 없음)을 보여 준다. 실패하면 로그를 심각도 "오류"로 걸러 먼저 본다.

---

# 3부. 용어 정리

### 서비스와 배포 구조

| 용어 | 뜻 |
|---|---|
| 로컬 환경 (local environment) | 내 컴퓨터. 끄면 서비스도 멈춘다 |
| 프론트엔드 (frontend) | 사용자가 브라우저에서 보는 화면 |
| 백엔드 (backend) | 요청을 받아 처리하고 결과를 돌려주는 서버 쪽 코드 |
| 런타임 (runtime) | 코드를 실행하는 언어 버전 (예: Python 3.13) |
| 의존성 (dependencies) | 코드가 가져다 쓰는 라이브러리 |
| 시스템 패키지 (system package) | 문서 변환 프로그램처럼 운영체제에 직접 설치하는 프로그램 |
| 컨테이너 이미지 (container image) | 코드·런타임·의존성·시스템 패키지를 묶은 빌드 결과물 |
| 서버리스 (serverless) | 서버를 직접 켜고 끄지 않고, 쓴 만큼 내고, 요청 수에 따라 자동으로 늘고 주는 방식 |
| 서버리스 컨테이너 | 컨테이너 이미지를 받아 서버리스로 실행하는 플랫폼 (예: Cloud Run) |
| 오토스케일링 (autoscaling) | 요청량에 맞춰 서버를 켜고 끄고 늘리고 줄이는 것 |
| 스케일 투 제로 (scale to zero) | 요청이 없으면 서버를 0개로 줄이는 동작. 실행 요금 0 |
| 요청 타임아웃 (request timeout) | 요청 하나를 처리할 수 있는 최대 시간. 콘솔 표기 "요청 제한 시간", 기본 5분, 최대 60분 |
| 작업 (Job) | 60분을 넘는 작업을 요청-응답이 아니라 따로 실행하는 방식 |

### Cloud Run 실행 단위

| 용어 | 뜻 |
|---|---|
| 소스 배포 (source deploy) | `--source .`로 폴더의 코드를 올려 빌드부터 배포까지 하는 방식 |
| buildpacks | 폴더 파일을 보고 무엇을 설치할지 정해 이미지로 묶는 도구 |
| Dockerfile | 이미지에 들어갈 것을 직접 정하는 파일 (6번 노드) |
| 리비전 (revision) | 배포할 때마다 남는 버전. 이미지와 설정을 함께 기록 |
| 인스턴스 (instance) | 리비전으로 실행되며 요청을 처리하는 컨테이너. 기본 상한 100개 |
| 동시성 (concurrency) | 인스턴스 하나가 동시에 처리하는 요청 수. 기본 80 |
| 콜드 스타트 (cold start) | 꺼져 있던 인스턴스를 켜느라 첫 응답이 늦어지는 것 |
| 서비스 URL (service URL) | 배포하면 Cloud Run이 붙여 주는 공개 주소 |
| 트래픽 (traffic) | 서비스로 들어오는 요청의 흐름 |
| 롤백 (rollback) | 문제가 생긴 새 버전 대신 이전 버전으로 되돌리는 것 |
| 트래픽 분할 (traffic splitting) | 리비전 사이에 트래픽 비율을 나눠 보내는 것 |
| 카나리 배포 (canary deployment) | 새 버전을 일부에게 먼저 보여 주고 문제가 없으면 비율을 늘리는 배포 |
| 헬스 체크 엔드포인트 | 서비스가 살아 있는지 알려 주는 주소 (`/health`) |
| PORT 환경변수 | Cloud Run이 넣어 주는 포트 번호 (기본 8080) |
| 리슨 (listen) | 포트를 열고 요청이 들어오기를 기다리는 것 |
| 할당량 (quota) | 프로젝트·리전별 사용 한도. 인스턴스 상한이 더 작아질 수 있다 |

### Google Cloud 구조와 도구

| 용어 | 뜻 |
|---|---|
| 클라우드 (cloud) | 데이터센터의 컴퓨터·저장 공간·네트워크를 빌려 쓰고 쓴 만큼 내는 서비스 |
| 결제 계정 (billing account) | 카드가 연결되어 요금이 나가는 곳 |
| 프로젝트 (project) | 서비스·이미지·시크릿을 만드는 곳. 결제 계정 하나가 연결된다 |
| 프로젝트 ID | 전 세계 고유, 변경 불가. 명령에 넣는 값 |
| 프로젝트 번호 | 자동으로 붙는 숫자. 기본 서비스 계정 이름에 들어간다 |
| API 사용 설정 (enable API) | 서비스를 쓰기 전에 프로젝트에서 그 서비스의 API를 켜는 것 |
| 리전 (region) | 서비스가 실행되는 데이터센터 위치. 이 과정은 `us-central1` |
| 영역 (zone) | `gcloud init`에서 묻는 Compute Engine 기본 영역. 이 과정에서는 안 쓴다 |
| 콘솔 (console) | Google Cloud 브라우저 화면 |
| gcloud CLI | 콘솔에서 하던 일을 터미널 명령으로 하게 해 주는 프로그램 |
| Cloud Shell | 콘솔 안의 터미널. gcloud가 이미 설치돼 있다 |
| 웹 미리보기 (web preview) | Cloud Shell에서 실행한 앱을 특정 포트로 여는 버튼 |
| 무료 체험 (free trial) | 90일, 300달러. 자동 결제 없음, 종료 후 30일 안에 안 바꾸면 리소스 삭제 |
| 모니터링 가능성 (Observability) 탭 | Cloud Run 서비스 상세의 탭. 측정항목과 로그가 안에 있다 |
| 업데이트 기록 (Revision history) 탭 | 리비전 목록("버전")이 나오는 탭 |
| 측정항목 (Metrics) | 컨테이너 인스턴스 수 같은 그래프 |
| 심각도 (Severity) | 로그 필터. "오류"를 골라 원인 줄을 찾는다 |

### 권한과 보안

| 용어 | 뜻 |
|---|---|
| 시크릿 (secret, 보안 비밀) | API 키처럼 밖에 드러나면 안 되는 값. 리전이 아니라 프로젝트에 속한다 |
| 시크릿 버전 (secret version) | 같은 시크릿 이름 아래의 값 버전. `latest` 또는 번호로 참조 |
| 키 교체 / 키 로테이션 (key rotation) | 키를 새 값으로 바꾸는 것. 같은 이름에 새 버전을 추가한다 |
| 일반 환경변수 `--update-env-vars` | 값이 리비전 설정에 그대로 기록되는 환경변수 |
| 시크릿 참조 `--update-secrets` | 환경변수가 Secret Manager 시크릿 버전을 참조하게 하는 설정 |
| 서비스 계정 (service account) | 사람 대신 프로그램이 쓰는 Google Cloud 계정 |
| 기본 서비스 계정 | `<프로젝트 번호>-compute@developer.gserviceaccount.com`. 소스 배포 빌드와 런타임에 쓰인다 |
| 런타임 서비스 계정 | 서비스가 실행되는 동안 쓰는 서비스 계정 |
| 서비스 계정 키 파일 | 유출되면 누구나 그 계정으로 행동할 수 있는 파일. 만들지 않는다 |
| 역할 (role) | 권한을 묶어 둔 단위 |
| Editor / Owner | 보는 권한과 바꾸는 권한을 폭넓게 주는 역할. 주지 않는다 |
| `roles/run.builder` | Cloud Run 빌더 역할. 소스 배포 빌드에 쓴다 |
| `roles/logging.logWriter` | 로그 쓰기 역할. 빌드가 실패했을 때 이 역할이 없다는 경고가 단서가 된다 |
| `roles/secretmanager.secretAccessor` | 시크릿 읽기 전용 역할 |
| 최소 권한 원칙 (principle of least privilege) | 작업에 꼭 필요한 권한만 주는 원칙 |
| 인증 없는 호출 허용 | `--allow-unauthenticated`. 로그인 없이 누구나 호출할 수 있다 |

### 파일

| 파일 | 하는 일 |
|---|---|
| `main.py` | 앱 코드 |
| `requirements.txt` | 설치할 라이브러리 목록 |
| `Procfile` | 컨테이너가 켜질 때 실행할 시작 명령 |
| `.python-version` | 쓸 Python 버전 (3.13 이상) |
| `.env` / `.env.example` | 로컬 환경변수 파일 / 값이 비어 있는 템플릿 |
| `.gitignore` | Git이 무시할 파일 목록 (`.env` 포함) |
| `.gcloudignore` | 소스 배포 때 올리지 않을 파일 목록 (`.env` 포함) |
| `CLAUDE.md` | 코딩 에이전트에게 주는 프로젝트 규칙 |
| `.claude/settings.json` | 에이전트가 실행할 수 있는 명령을 정하는 권한 설정 |

---

# 4부. 실습 정리

전체 흐름은 이렇다.

```text
가입·프로젝트 → gcloud 설치·init → 리전·API 4개
 → hello 앱 만들기 → 빌더 역할 → hello 배포 → 콘솔에서 다섯 단계 찾기
 → 재배포·롤백·트래픽 분할 → --to-latest
 → 에이전트 서비스 로컬 실행 → .env가 빠지는지 확인
 → friend-agent 배포(실패) → 로그로 원인 확인
 → Secret Manager에 키 → 시크릿 하나에만 읽기 권한 → 이름으로 연결 → 답 확인
 → hello 서비스·이미지 정리
```

## 실습 1. Google Cloud 준비

1. **무료 체험 시작**: cloud.google.com/free → 무료로 시작하기 → 국가, 약관, 결제 정보 → 콘솔로 이동. 결제 > 개요에서 남은 크레딧과 기간을 확인한다.
2. **새 프로젝트 만들기**: 자동으로 생긴 My First Project 대신 과정용 프로젝트를 새로 만든다. 이름 아래의 **프로젝트 ID를 꼭 적어 둔다**(뒤에 숫자가 붙을 수 있다). 결제 계정은 무료 체험 계정을 고른다.
3. **gcloud CLI 설치**

```bash
# macOS, Homebrew가 있을 때
brew install --cask gcloud-cli

# macOS, 공식 압축 파일 (uname -m 이 arm64 면 darwin-arm, x86_64 면 darwin-x86_64)
cd ~
tar -xf google-cloud-cli-darwin-arm.tar.gz
./google-cloud-sdk/install.sh        # 질문에는 모두 Y. 끝나면 터미널을 새로 연다

# 설치 확인 (새 터미널에서)
gcloud --version
```

Windows는 `GoogleCloudSDKInstaller.exe`를 실행하고 끝나면 PowerShell 창을 새로 연다.

4. **로그인과 기본 설정**: `gcloud init`은 브라우저에서 계정을 직접 골라야 해서 **코딩 에이전트가 대신할 수 없다.**

```bash
gcloud init
gcloud config set project <PROJECT_ID>      # init에서 못 골랐거나 바꿀 때
gcloud config set run/region us-central1    # Cloud Run 기본 리전
gcloud auth list                            # ACTIVE 칸에 * 붙은 계정
gcloud config list                          # account, project, [run] region 확인
```

5. **API 네 개 켜기** (프로젝트에 결제 계정이 연결돼 있어야 켜진다)

```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
gcloud services list --enabled
```

에이전트에게 맡길 때는 "실행 전에 대상 프로젝트 ID를 먼저 보여 달라"고 하고 그 ID가 방금 만든 프로젝트와 같은지 확인한 뒤 승인한다.

### 자주 막히는 곳

| 증상 | 확인할 것 |
|---|---|
| `command not found: gcloud` | 터미널을 새로 열었는가. 설치 스크립트의 PATH 질문에 Y로 답했는가 |
| 카드가 거절된다 | 해외 결제가 되는 카드인가 |
| 크레딧이 안 보인다 | 예전에 Google Cloud·Firebase·Maps에 돈을 낸 계정인가 |
| 회사·학교 계정으로 안 들어가진다 | 관리자가 막아 둔 경우가 많다. 개인 계정으로 바꾼다 |
| `gcloud init`에서 브라우저가 안 열린다 | 터미널에 나온 주소를 복사해 직접 연다 |
| 회사 컴퓨터라 설치가 막힌다 | Cloud Shell을 쓴다 |
| API를 켜는데 결제 오류가 난다 | 프로젝트에 결제 계정이 연결돼 있는가 |

## 실습 2. hello 앱으로 배포 경로 먼저 검증하기

처음부터 에이전트 서비스를 올리면 실패했을 때 원인이 배포 과정인지 코드인지 가리기 어렵다. 그래서 화면 한 장과 `/health`만 있는 앱을 실습 저장소 **밖**의 `my-hello` 폴더에 만든다.

```python
# my-hello/main.py
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

@app.get("/", response_class=HTMLResponse)
def home():
    return "<h1>안녕하세요, 첫 배포입니다</h1>"

@app.get("/health")
def health():
    return {"status": "ok"}
```

```text
# my-hello/requirements.txt
fastapi>=0.115
uvicorn>=0.30

# my-hello/Procfile
web: uvicorn main:app --host 0.0.0.0 --port $PORT

# my-hello/.python-version
3.13
```

- 포트는 8080처럼 숫자로 고정하지 않고 **`$PORT`**를 쓴다. Cloud Run이 넣어 준 포트를 앱이 리슨해야 요청이 전달된다.

**빌드 권한 먼저 주기**: 소스 배포의 빌드는 기본 서비스 계정으로 실행된다. 역할 없이 배포하면 `Build failed`로 끝나는데 로그를 남길 권한도 없어 **빌드 로그마저 비어 있다.** 그래서 빌더 역할 하나를 미리 준다.

```bash
gcloud projects describe <PROJECT_ID> --format="value(projectNumber)"
gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" \
  --role="roles/run.builder"
```

**배포** (`my-hello/` 안에서)

```bash
gcloud run deploy hello --source . --region us-central1 --allow-unauthenticated
```

- 처음이면 이미지 저장소 `cloud-run-source-deploy`를 만들겠냐고 묻는다. 이미지를 보관할 곳이니 **Y**.
- `Service URL`이 나오면 열어 보고 끝에 `/health`를 붙여 `{"status":"ok"}`가 나오면 성공이다.

**콘솔에서 다섯 단계 찾기**

| 단계 | 찾는 곳 | 보이는 것 |
|---|---|---|
| 빌드 | Cloud Build > 기록 | 맨 위 줄이 방금 빌드, 빌드 ID를 누르면 로그 |
| 이미지 | Artifact Registry > cloud-run-source-deploy > hello | 배포마다 한 줄씩 쌓인다 |
| 리비전 | Cloud Run > hello > 업데이트 기록 탭 | `hello-00001-xxx`, 트래픽 100% |
| 인스턴스 | 모니터링 가능성 > 측정항목 > 컨테이너 인스턴스 수 | 기간을 1시간으로 줄이면 잘 보인다 |
| 요청 로그 | 모니터링 가능성 > 로그 | `GET 200 /health` 같은 줄 |

공개 주소라 **모르는 곳에서 온 요청도** 로그에 함께 쌓인다. 문제가 생기면 가장 먼저 여는 곳이 이 로그 화면이다.

## 실습 3. 다시 배포하고 롤백하기

```bash
# main.py 문구를 "두 번째 배포입니다"로 바꾼 뒤
gcloud run deploy hello --source . --region us-central1 --allow-unauthenticated

# 리비전 목록
gcloud run revisions list --service hello --region us-central1

# 롤백: 트래픽 100%를 첫 리비전으로
gcloud run services update-traffic hello --region us-central1 --to-revisions <첫 리비전>=100

# 트래픽 분할: 50%씩
gcloud run services update-traffic hello --region us-central1 --to-revisions <첫 리비전>=50,<둘째 리비전>=50
for i in $(seq 1 10); do curl -s <서비스 URL>; echo; done

# 꼭 최신으로 되돌리기
gcloud run services update-traffic hello --region us-central1 --to-latest
```

| 시점 | hello-00001 | hello-00002 |
|---|---|---|
| 재배포 직후 | 0% | 100% |
| 롤백 후 | 100% | 0% |
| 분할 후 | 50% | 50% |
| `--to-latest` 후 | 0% | 100% |

- 리비전 이름은 목록에서 그대로 복사한다.
- `update-traffic` 뒤에 `...-uc.a.run.app`처럼 모양이 다른 URL이 나올 수 있다. 같은 서비스를 가리키는 다른 형식이라 원래 서비스 URL을 그대로 쓴다.

## 실습 4. 에이전트 서비스를 로컬에서 먼저 실행하기

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                 # Windows: copy .env.example .env
```

- 키는 **편집기로 `.env`를 직접 열어** 넣는다. 에이전트 대화창에 붙여 넣으면 대화 기록에 남는다. 에이전트에게는 ".env 내용은 읽거나 출력하지 마"라고 명시한다.
- `LLM_PROVIDER=fake`를 `openai`(Gemini 키면 `gemini`)로 바꾸고 `LLM_API_KEY=` 뒤에 키를 넣는다.

```bash
uvicorn app.main:app --port 8080     # http://localhost:8080

# .env 가 빠지는지 확인
git status                                   # .env 가 안 보여야 한다
grep -n "^.env$" .gitignore .gcloudignore    # 두 파일 모두에서 나와야 한다
```

- 캐릭터를 만들고 몇 마디 걸어 답이 오는지 본다. 오른쪽 **"이번 턴" 패널**에 표시되는 걸린 시간이 다음 노드에서 요청 타임아웃을 정하는 기준이 된다.
- 답은 오는데 진짜 LLM 같지 않으면 시작 로그에 찍힌 provider 값이 `fake`인지 본다.

## 실습 5. 에이전트 서비스 배포, 실패, 로그 읽기

```bash
# 저장소 루트에서
gcloud run deploy friend-agent --source . --region us-central1 --allow-unauthenticated
```

빌드는 성공하고 "PORT=8080에서 시작하지 못했다"로 실패한다. 원인은 로그에서 찾는다.

> Cloud Run > friend-agent > 모니터링 가능성 > 로그 → 심각도 "오류" → `LLM_API_KEY 환경변수가 없어 앱을 시작하지 않습니다.`

에이전트에게 물을 때는 이렇게 쓴다.

```text
friend-agent 배포가 실패했어. 실패한 리비전의 Cloud Run 로그를 읽고, 로그에 적힌 내용을 근거로 원인을 설명해 줘.
아직 아무것도 고치지 마.
```

## 실습 6. Secret Manager로 키 연결하기

1. **시크릿 만들기 (콘솔에서 직접)**: Secret Manager → 보안 비밀 만들기 → 이름 `llm-api-key`, 값에 키 → 만들기. 버전 1이 "사용 설정됨"이면 성공이다.
2. **시크릿 하나에만 읽기 권한 주고 연결하기**

```bash
gcloud secrets add-iam-policy-binding llm-api-key \
  --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

gcloud run services update friend-agent --region us-central1 \
  --update-secrets LLM_API_KEY=llm-api-key:latest
# Gemini 키라면 끝에 --update-env-vars LLM_PROVIDER=gemini
```

- 승인 전 확인: 역할이 읽기 전용 `secretAccessor`인가, 대상이 프로젝트 전체가 아니라 **시크릿 하나**(`gcloud secrets ...`)인가.
- **성공 확인**: 서비스 URL에서 캐릭터를 만들고 말을 걸어 답이 와야 한다. `/health`는 키를 안 쓰므로 이걸로는 키 연결을 확인할 수 없다.
- **리비전 확인**: 업데이트 기록 탭 → 맨 위 리비전 → 환경 변수에서 `LLM_API_KEY` 값이 키 대신 **`보안 비밀:llm-api-key:latest`**로 보이면 된다.

## 실습 7. 연습용 서비스 정리

서비스를 지워도 이미지는 Artifact Registry에 남는다. 무료 저장 공간은 월 0.5GB라 남겨 두면 비용이 나갈 수 있다.

```bash
gcloud run services delete hello --region us-central1
gcloud artifacts packages delete hello --repository cloud-run-source-deploy --location us-central1
gcloud artifacts packages list --repository cloud-run-source-deploy --location us-central1   # friend-agent만 남았는지
```

- 저장소 `cloud-run-source-deploy` **자체는 지우지 않는다.** friend-agent 이미지도 들어 있어서 통째로 지우면 서비스 중인 에이전트의 이미지까지 사라진다.
- 삭제 확인 질문에는 리전이 안 나오므로 명령의 서비스 이름과 `--region`을 다시 보고 Y를 누른다.

## 명령어 한 장 요약

```bash
# 설정
gcloud init
gcloud config set project <PROJECT_ID>
gcloud config set run/region us-central1
gcloud config list

# API
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com

# 빌드 권한
gcloud projects add-iam-policy-binding <PROJECT_ID> --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" --role="roles/run.builder"

# 배포
gcloud run deploy <서비스> --source . --region us-central1 --allow-unauthenticated

# 리비전과 트래픽
gcloud run revisions list --service <서비스> --region us-central1
gcloud run services update-traffic <서비스> --region us-central1 --to-revisions <REV>=100
gcloud run services update-traffic <서비스> --region us-central1 --to-latest

# 시크릿 (값은 콘솔에서 직접)
gcloud secrets add-iam-policy-binding llm-api-key --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" --role="roles/secretmanager.secretAccessor"
gcloud run services update friend-agent --region us-central1 --update-secrets LLM_API_KEY=llm-api-key:latest

# 정리
gcloud run services delete hello --region us-central1
gcloud artifacts packages delete hello --repository cloud-run-source-deploy --location us-central1
```

---

# 5부. 복습 질문과 남은 빈칸

## 복습 질문

**Q1.** PDF 여러 개를 읽는 에이전트가 요청 하나에 10분쯤 걸리고 PDF 변환에 운영체제 프로그램이 필요하다. 서버리스 컨테이너에 올리는 이유는?

<details><summary>답</summary>
요청 타임아웃을 10분 넘게 늘릴 수 있고 시스템 패키지를 이미지에 직접 넣을 수 있어서다. 스케일 투 제로는 Vercel과의 공통점이라 이유가 되지 않는다.
</details>

**Q2.** 프로젝트 이름은 `friend-agent-course`, ID는 `friend-agent-course-471203`이다. `gcloud config set project`에 넣을 값은?

<details><summary>답</summary>
프로젝트 ID인 <code>friend-agent-course-471203</code>이다.
</details>

**Q3.** 배포 중 권한 오류가 났고 에이전트가 서비스 계정에 Editor 역할을 주자고 한다. 어떻게 해야 하나?

<details><summary>답</summary>
승인하지 않는다. 오류 메시지에 나온 작업에 필요한 역할 하나만 주게 한다(최소 권한 원칙).
</details>

**Q4.** hello를 배포했는데 서비스 URL에서 화면이 안 나온다. 콘솔을 어떤 순서로 열어 볼까?

<details><summary>답</summary>
Cloud Build 기록 → Artifact Registry 이미지 → 업데이트 기록 탭(리비전) → 측정항목(인스턴스) → 로그 순서로 연다. 배포 명령이 처리한 순서를 그대로 따라간다.
</details>

**Q5.** 코드는 그대로 두고 요청 타임아웃 설정만 바꿨다. Cloud Run에서 무엇이 달라지나?

<details><summary>답</summary>
새 리비전이 하나 생긴다. 리비전에는 이미지뿐 아니라 설정도 기록되기 때문이다.
</details>

**Q6.** 로컬 `.env`에 키를 넣고 같은 폴더에서 `gcloud run deploy --source .`를 하면 서버의 앱은 키를 어떻게 얻나?

<details><summary>답</summary>
얻지 못한다. <code>.gcloudignore</code>가 <code>.env</code>를 빼고 올리므로 서버에는 키가 없고 따로 전달해야 한다.
</details>

**Q7.** 동료가 "Secret Manager는 번거로우니 `--update-env-vars LLM_API_KEY=<값>`을 쓰자"고 한다. 무슨 일이 생기나?

<details><summary>답</summary>
키 값이 리비전 설정에 그대로 기록된다. 프로젝트를 볼 수 있는 사람이 콘솔에서 읽을 수 있고, 키를 바꿔도 이전 리비전에 남고, 명령 기록과 대화 기록에도 남는다.
</details>

**Q8.** 첫 배포의 터미널 메시지는 포트를 말했지만 원인은 키였다. 메시지만 보고 고쳤다면 어떻게 됐을까? 어떻게 막을 수 있나?

<details><summary>답</summary>
멀쩡한 포트 설정을 고쳤을 것이다. 직접 고칠 때는 로그(심각도 오류)부터 보고 에이전트에게는 "로그를 근거로", "아직 고치지 마"를 함께 요청한다.
</details>

## 꼭 가져갈 것

1. Vercel과 Cloud Run은 둘 다 서버리스다. 차이는 **런타임과 의존성을 누가 정하느냐**다.
2. Google 계정 ⊃ 결제 계정 ⊃ 프로젝트 → API → 리전. 명령에는 **프로젝트 ID**, 콘솔에서는 **선택된 프로젝트부터** 확인한다.
3. 배포 명령 하나 = **빌드 → 이미지 → 리비전 → 인스턴스 → 서비스 URL.**
4. 리비전은 **이미지 + 설정**이다. 롤백은 다시 빌드하지 않고 트래픽만 옮기고, 끝나면 `--to-latest`로 돌려놓는다.
5. 명령을 실행하기 전에 무엇을 **만들고 바꾸고 지우고 공개하는지** 읽는다. 권한은 **역할 하나를 대상 하나에** 준다.
6. `.env`는 저장소에도 배포에도 가지 않는다. 서버 키는 **Secret Manager에 두고 이름으로** 연결한다.
7. **터미널 메시지는 결과, 로그는 원인**이다.

## 다음 노드로 넘긴 빈칸

에이전트 서비스는 공개 주소에서 동작하고 키도 숨겼다. 하지만 운영 설정은 아직 하나도 걸지 않았다.

| 남은 빈칸 | 왜 문제인가 | 채우는 곳 |
|---|---|---|
| 요청 타임아웃이 기본값 | 긴 에이전트 작업이 중간에 끊길 수 있다 | 3번 노드 |
| 인스턴스가 최대 100개까지 늘 수 있다 | 요청이 몰리면 요금이 갑자기 는다 | 3번 노드 (`--max-instances`) |
| 누구나 부를 수 있는 주소 | 요청마다 LLM API 비용이 나간다 | 3번 노드 (사용 한도) |
| 시크릿 읽기 권한이 공유 기본 서비스 계정에 있다 | 같은 계정을 쓰는 다른 서비스도 키를 읽는다 | 4번 노드 (런타임 전용 서비스 계정, 기본 계정의 권한 회수) |

이제 남은 과제를 리비전, 인스턴스, 서비스 계정 같은 이름으로 설명할 수 있게 됐으므로 무엇부터 다룰지 정할 수 있다. 다음 글은 [3번 노드: Cloud Run에서 AI 서비스 운영하기]({{ site.baseurl }}{% post_url 2026-12-01-day-52 %})로 이어진다.
