---
layout: post
title: "[모듈 정리] Dockerfile로 실행 환경 정하기: 이론, 개념, 용어, 실습 한 번에 보기"
date: 2026-12-05 00:00:00 +0900
categories: [일지]
tags: [정리, 클라우드, 배포, Docker, 보안]
---

> 범위: AI 서비스 인 프로덕션 6번 노드 "Dockerfile로 실행 환경 정하기" (1강 들어가며 ~ 8강 정리와 회고)
>
> 실습 대상: AI 친구 에이전트 서비스의 사진 글자 읽기(OCR) 기능, `friend-agent-staging` / `friend-agent` (Cloud Run `us-central1`)
>
> 그날 일지: [12/4: Dockerfile로 실행 환경 정하기, 로컬에선 되는데 서버에선 안 되는 이유]({{ site.baseurl }}{% post_url 2026-12-04-day-54 %}) · 앞 정리: [GitHub Actions로 자동 배포하기]({{ site.baseurl }}{% post_url 2026-12-10-github-actions-deploy %}) · 모듈 전체: [AI 서비스 인 프로덕션 모듈 총정리]({{ site.baseurl }}{% post_url 2026-12-10-production-summary %})

## 들어가며

12/4 일지는 하루 동안 배운 흐름을 따라 적었다. 이번 글은 교안을 처음부터 다시 읽고 이 노드 하나를 **이론 → 개념 → 용어 → 실습** 순서로 다시 정리했다. 일지에서 짧게 넘어간 **Docker 기초 실습(컨테이너 파일 변경, 포트 연결), 이미지 안 들여다보기, 추가 과제**도 포함했다.

1. **1부 이론**: 왜 staging에서만 실패했는지, 이미지와 컨테이너, 포트, Dockerfile 한 줄씩 읽기, 레이어 캐시, 검토 체크리스트, 배포할 때 달라지는 것.
2. **2부 핵심 개념 정리**
3. **3부 용어 정리**
4. **4부 실습 정리**
5. **5부 복습 질문과 남은 빈칸**

### 이 노드가 푸는 문제

5번 노드까지 만든 상태는 이렇다. staging과 production이 나뉘어 있다. CI를 통과한 변경이 staging 브랜치에서는 `friend-agent-staging`에, main에서는 승인을 거쳐 `friend-agent`에 배포된다. 배포 방식은 저장소 코드를 그대로 올리는 **소스 배포**이고 이미지는 Cloud Run이 **buildpacks**로 알아서 만든다.

여기에 **OCR 기능**이 새로 들어왔다. 이 기능은 동아리 공지나 수업 일정표 **사진을 보내면 글자를 읽어 입력창에 넣고 일정을 약속으로 저장한다.** PR로 들어와 CI도 통과했고 staging과 production에 이미 배포돼 있다(기본값은 꺼짐).

- **로컬에서 켜면 잘 된다.**
- **staging에서 켜고 같은 사진을 보내면 "사진을 읽지 못했다"는 안내가 뜬다.**
- 코드는 한 글자도 다르지 않다.

이 노드의 목표는 **로컬 컨테이너, staging, production이 같은 사진을 같은 결과로 읽게 하는 것**이다. 그래서 실행 환경을 직접 적은 **Dockerfile과 `.dockerignore`를 저장소에 넣는다.**

---

{% raw %}

# 1부. 이론

## 1. 같은 코드인데 서버에서만 실패한 이유

### pytesseract는 혼자서 글자를 못 읽는다

OCR 코드(`app/ocr.py`)는 **pytesseract**라는 Python 라이브러리로 사진을 읽는다. 그런데 pytesseract는 직접 글자를 읽지 않고 운영체제에 설치된 **tesseract** 프로그램을 불러 쓰는 **래퍼 라이브러리**다.

그래서 `requirements.txt`로 라이브러리를 설치하는 것만으로는 부족하다. **tesseract 프로그램과 한국어 데이터를 운영체제에 시스템 패키지로 따로 설치해야 한다.**

### 로컬과 서버에 들어 있는 것 비교

| 구성 요소 | 로컬 (OCR 성공) | buildpacks가 만든 이미지 (OCR 실패) |
|---|---|---|
| 에이전트 서비스 코드 | ✓ 저장소에서 받음 | ✓ 소스 배포로 업로드 |
| Python 3.13 | ✓ 직접 설치 | ✓ `.python-version`을 보고 준비 |
| pytesseract 등 라이브러리 | ✓ `pip install -r requirements.txt` | ✓ `requirements.txt`를 보고 설치 |
| **tesseract 프로그램** | ✓ `brew install`로 직접 설치 | **✗ 없음. 코드만 보고는 필요한지 알 수 없다** |
| **한국어 데이터** | ✓ `tesseract-lang`으로 직접 설치 | **✗ 없음** |

- 코드와 Python 라이브러리는 양쪽에 똑같이 들어간다. **차이는 운영체제에 설치하는 시스템 패키지**다.
- 로컬에서 tesseract를 설치한 기록은 내 컴퓨터에만 남았고 **저장소에 들어가지 않았다.** buildpacks는 저장소 파일만 보고 이미지를 만드니 알 수가 없다.

### 원인은 로그에서 찾는다

화면 안내에는 결과만 나온다. Cloud Run 로그에서 심각도 "오류"로 거르면 원인 줄이 보인다.

```text
ERROR tesseract 프로그램을 찾을 수 없습니다. 실행 환경에 tesseract 가 설치되어 있지 않습니다.
POST /api/ocr 500
```

### 배포는 왜 성공했나

앱은 **시작할 때 tesseract를 찾지 않고 사진 요청을 처리할 때 부른다.** 그래서 서비스는 정상으로 시작했고 배포도 성공했다. 다른 대화 기능도 그대로 쓸 수 있었다. 문제는 사진 요청이 들어온 순간에만 드러났다.

### CI는 왜 못 잡았나

- 템플릿의 OCR 테스트는 **기능이 꺼져 있을 때 요청을 거절하는지만** 확인한다.
- 테스트가 도는 GitHub 러너와 staging 이미지는 **서로 다른 실행 환경**이다. 러너에서 통과했다고 staging 이미지에 tesseract가 있다는 뜻이 아니다.

> 실행 환경을 내가 정하려면 **이미지를 만드는 방법 자체를 파일로 적어 저장소에 넣어야** 한다. 그 파일이 Dockerfile이다.

## 2. 이미지와 컨테이너

| | 이미지 (image) | 컨테이너 (container) |
|---|---|---|
| 무엇인가 | 운영체제 기본 파일, 프로그램, 라이브러리, 코드, 시작 명령까지 묶은 파일 | 그 이미지를 **실행한 것** |
| 바뀌나 | 한 번 만들면 **바뀌지 않는다** | 자기 메모리와 파일 변경을 따로 가진다 |
| 몇 개 | 하나 | 같은 이미지로 여러 개 띄울 수 있다 |
| 지우면 | | 그 안에서 생긴 변경도 함께 사라진다. 이미지는 그대로 |

```text
이미지 friend-agent:local
  운영체제 기본 파일 / Python 3.13 / tesseract, 한국어 데이터 / 라이브러리 / 코드 / 시작 명령
  (만든 뒤 바뀌지 않는다. 키 같은 시크릿은 넣지 않는다)
        │ docker run (실행할 때 환경변수, 포트를 건넴)
        ├─▶ 컨테이너 1: 실행 중인 프로세스, 자기 메모리와 파일 변경
        └─▶ 컨테이너 2: 같은 이미지에서 시작했지만 컨테이너 1과 메모리를 나누지 않음
```

### Cloud Run 용어와 같은 구조다

| Cloud Run | Docker |
|---|---|
| 리비전 | **이미지 + 설정**(환경변수, 요청 타임아웃 등) |
| 인스턴스 | 그 리비전으로 **실행 중인 컨테이너** |

새 리비전을 배포하면 대화 기록이 사라지던 일도 이걸로 설명된다. 기록은 컨테이너의 메모리에 있었다. 새 리비전은 새 컨테이너로 실행됐다.

### 시크릿을 이미지에 넣지 않는 이유

이미지 파일은 저장소에 올라간 뒤 여러 곳에서 내려받아 실행된다. **안에 든 값은 이미지를 받은 누구나 꺼내 볼 수 있다.** 그래서 키는 이미지에 넣지 않고 **실행할 때 건넨다.**

### Docker Desktop, 데몬, 태그

- **Docker Desktop**: macOS와 Windows에서 컨테이너를 실행하게 해 주는 프로그램이다. 컨테이너가 쓰는 리눅스 환경을 컴퓨터 안에 띄우고 `docker` 명령과 이미지·컨테이너 화면을 함께 준다.
- **데몬(daemon)**: 실제로 이미지를 만들고 컨테이너를 실행하는 프로그램이다. `docker info`가 데몬에 연결하지 못하면 Docker Desktop이 꺼져 있는 것이다.
- **태그(tag)**: 같은 이름의 이미지 중 어느 것인지 가리키는 이름이다. `python:3.13-slim-bookworm`에서 콜론 뒤가 태그이고 `friend-agent:local`은 friend-agent 이미지의 `local` 태그다.
- 개인과 교육 목적은 무료이지만 **직원 250명 초과 또는 연 매출 1천만 달러 초과 회사와 정부 기관**은 유료 구독이 필요하다.

## 3. 포트: 컨테이너는 네트워크도 따로 가진다

**포트**는 한 컴퓨터에서 여러 프로그램이 네트워크를 함께 쓸 때, 들어온 연결을 어느 프로그램에 줄지 정하는 번호다. `localhost`가 어느 컴퓨터인지를 가리킨다면 `:9000`은 그 컴퓨터의 어느 프로그램인지를 가리킨다. **한 포트에서는 한 프로그램만** 기다릴 수 있다.

- 컨테이너에는 파일뿐 아니라 **네트워크도 따로** 있다. 컨테이너 안에서 8000번을 열어도 내 컴퓨터 8000번과는 이어져 있지 않다.
- `docker run -p 9000:8000`에서 **앞은 내 컴퓨터 포트이고 뒤는 컨테이너 안 포트**다. 내 컴퓨터 9000번으로 온 요청을 Docker가 컨테이너 8000번으로 넘긴다.
- 컨테이너마다 네트워크가 따로라 **안쪽 포트는 모두 같아도 부딪히지 않는다.** 여러 개를 띄울 때는 바깥 포트만 바꾼다.

```text
내 컴퓨터 :9000 ──▶ 컨테이너 web-a :8000
내 컴퓨터 :9001 ──▶ 컨테이너 web-b :8000
내 컴퓨터 :8000 ──▶ (아무것도 없음, 열리지 않는다)
```

Cloud Run은 이 연결을 대신 해 주고 요청을 보낼 안쪽 포트를 **PORT 환경변수(기본 8080)**로 알려 준다. 그래서 에이전트 서비스는 포트를 코드에 고정하지 않고 PORT 환경변수를 읽는다.

## 4. Dockerfile 한 줄씩 읽기

Dockerfile에는 실행 환경을 **처음부터 끝까지** 적는다. 어떤 이미지에서 출발할지, 어떤 시스템 패키지와 라이브러리를 설치할지, 코드를 어디에 둘지, 누구의 권한으로 어떤 명령으로 실행할지가 모두 이 파일에 들어간다.

```dockerfile
FROM python:3.13-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser
USER appuser

CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

| 줄 | 하는 일 |
|---|---|
| `FROM python:3.13-slim-bookworm` | 공식 Python 3.13 이미지에서 시작. `slim`은 작은 버전, `bookworm`은 Debian 버전 |
| `RUN apt-get ... tesseract-ocr tesseract-ocr-kor` | Debian 패키지 관리자로 tesseract와 한국어 데이터 설치. 마지막에 패키지 목록을 지워 이미지 크기를 줄인다 |
| `WORKDIR /app` | 이후 명령을 실행하고 파일을 둘 폴더 |
| `COPY requirements.txt .` → `RUN pip install` | **라이브러리 목록만 먼저** 복사해 설치 |
| `COPY . .` | 나머지 코드 복사. `.dockerignore`에 적힌 파일은 빠진다 |
| `RUN useradd` → `USER appuser` | root 권한이 없는 **non-root 사용자**를 만들어 그 사용자로 실행 |
| `CMD [...]` | 컨테이너가 시작할 때 실행할 명령 |

`CMD` 줄의 두 가지 설정:

- `${PORT:-8080}`: PORT 값이 있으면 그 값, 없으면 8080.
- `exec`: 셸 대신 uvicorn을 컨테이너의 첫 프로세스로 실행한다. 그래야 **Ctrl+C와 종료 신호를 uvicorn이 직접 받는다.** 빠지면 Ctrl+C로 컨테이너가 안 멈춘다.

> 에이전트에게 Dockerfile을 맡겨도 **무엇을 넣을지는 요청문에 직접 적는다.** 에이전트는 요청받은 대로 쓸 뿐, Python 버전을 고정할지 root로 실행할지 같은 판단을 대신 정해 주지 않는다.

### Procfile과 .python-version은?

buildpacks가 시작 명령과 Python 버전을 정할 때 쓰던 파일이다. Dockerfile이 생기면 **시작 명령은 CMD 줄이, Python 버전은 FROM 줄이** 정한다. 두 파일은 지우지 않아도 된다. 다만 Dockerfile과 값이 다르면 헷갈리니 같은 버전인지 한 번 확인해 둔다.

## 5. 레이어와 레이어 캐시: 줄 순서가 중요한 이유

이미지는 Dockerfile의 줄을 따라 쌓인다. **줄 하나가 만든 파일 변경 묶음이 레이어**다. 빌드할 때 Docker는 위에서부터 내려오면서 **바뀌지 않은 줄은 이전 빌드의 레이어를 다시 쓰고 처음 바뀐 줄부터 아래를 새로 만든다.** 이게 레이어 캐시다.

| 레이어 | 내용 | 크기 (로컬 측정, 2026년 10월) |
|---|---|---|
| `FROM python:3.13-slim-bookworm` | 베이스 이미지 | 약 225MB |
| `RUN apt-get install ...` | 시스템 패키지 | 약 95MB |
| `COPY requirements.txt` / `RUN pip install` | 라이브러리 | 약 89MB |
| `COPY . .` | 에이전트 서비스 코드 | **약 0.2MB** |
| `RUN useradd` / `USER appuser` | non-root 사용자 | 거의 0 |
| `CMD ...` | 시작 명령 | 0 |

- 전체 이미지는 약 465MB였고 코드는 1MB도 안 된다. 크기는 베이스 이미지, tesseract, 라이브러리가 거의 다 차지한다.
- **오래 걸리는 설치는 위에, 자주 바뀌는 코드 복사는 아래에** 둔다. 코드만 고쳐 다시 빌드하면 위의 세 칸은 캐시를 쓰고 `COPY . .`부터만 다시 만든다.
- `requirements.txt`를 먼저 복사하는 것도 같은 이유다. 코드 전체를 먼저 복사했다면 코드 한 줄만 고쳐도 라이브러리 설치를 매번 다시 했을 것이다.

## 6. Dockerfile 검토 체크리스트 다섯 가지

에이전트가 쓴 파일이든 복사한 파일이든 이 다섯 가지로 본다. 하나라도 걸리면 그 부분만 고쳐 달라고 다시 요청한다.

| 확인할 것 | 이유 |
|---|---|
| 베이스 이미지와 Python 버전이 **고정**돼 있는가 (`python:latest`가 아닌가) | latest는 새 Python 버전이 나오면 그 버전이 들어와 결과가 달라질 수 있다 |
| **tesseract와 한국어 데이터**를 설치하는 줄이 있는가 | 서버에 없던 것 |
| `.dockerignore`에 **`.env`**가 있는가 | 빠지면 `COPY . .`이 API 키가 든 파일을 이미지에 넣는다 |
| 실행 명령이 **PORT 환경변수**를 쓰는가 | Cloud Run은 정해 준 포트로 요청을 보내므로, 다른 포트를 리슨하면 시작에 실패한다 |
| **non-root 사용자**로 실행하는가 | 앱에 문제가 생겨도 컨테이너 안에서 할 수 있는 일을 줄인다 |

버전을 적은 태그도 보안 패치 때 같은 이름으로 새 이미지가 올라온다. 확인한 이미지를 그대로 내보내는 방법은 7번 노드에서 다룬다.

## 7. 키는 실행할 때 건넨다

```bash
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local
```

- `--env-file .env`는 로컬 `.env`의 값을 컨테이너의 환경변수로 넘긴다. `.env` **파일 자체는 `.dockerignore` 때문에 이미지에 들어가지 않는다.**
- 이렇게 하면 같은 이미지를 키만 바꿔 다른 곳에서 실행할 수 있고 **이미지가 밖으로 나가도 키는 따라가지 않는다.** Cloud Run에서는 Secret Manager가 같은 역할을 한다.

### 로컬에서 만든 이미지는 서버에 올리지 않는다

서버용 이미지는 배포 과정에서 같은 Dockerfile로 다시 만든다. 이유는 두 가지다.

1. 로컬과 서버의 **CPU 아키텍처**(amd64, arm64처럼 CPU가 실행할 수 있는 명령 형식)가 다를 수 있다.
2. 로컬에서 만든 이미지는 **누가 언제 어떤 코드로 만들었는지 기록이 남지 않는다.**

## 8. 배포할 때 달라지는 것

### 소스 배포는 Dockerfile이 있으면 그걸로 빌드한다

`deploy.yml`은 계속 소스 배포를 쓴다. 그런데 Cloud Run의 소스 배포는 **올라온 코드에 Dockerfile이 있으면 buildpacks 대신 그 Dockerfile로 이미지를 만든다.** 그래서 Dockerfile과 `.dockerignore`를 커밋하기만 하면 된다.

### 워크플로에서 고칠 곳은 한 군데: `--clear-base-image`

buildpacks로 배포한 서비스에는 빌드에 쓴 Google 베이스 이미지가 서비스 설정에 기록돼 있다. 이 기록은 **자동 베이스 이미지 업데이트**(Google이 관리하는 베이스 이미지에 보안 패치를 자동 적용하는 기능)에 쓰인다. 이 기능은 buildpacks 베이스 이미지에서만 동작한다. 기록이 남은 채 Dockerfile로 배포하면 이렇게 멈춘다.

```text
Missing required argument [--clear-base-image]
```

이제 베이스 이미지는 FROM 줄이 정하므로 `deploy.yml`의 `flags:` 줄 끝에 `--clear-base-image`를 붙여 기록을 지운다. 대신 베이스 이미지의 보안 패치는 **다시 빌드해 배포할 때** 들어오고, Python이나 Debian 버전을 올릴 때는 FROM 줄을 바꾼다.

### 올라가는 파일은 두 번 걸러진다

```text
저장소 폴더
  ─(1) 소스 배포가 업로드할 때: .gcloudignore 에 적힌 파일을 뺀다
  ─(2) 빌드할 때 COPY . . 이: .dockerignore 에 적힌 파일을 다시 뺀다
  ─▶ 이미지
```

**두 파일 모두 `.env`를 빼고 있는지** 커밋 전에 확인한다.

### 배포 파이프라인에서 바뀐 칸

```text
코드(PR) → CI(러너에서 테스트)
 → 빌드 ① Dockerfile로 이미지 (sha256:a1b2…) → staging
 → 승인(Required reviewers)
 → 빌드 ② 같은 Dockerfile로 다시 이미지 (sha256:9f8e…) → production
```

- 바뀐 것은 **빌드 칸 두 개**다. buildpacks가 알아서 정하던 베이스 이미지, 시스템 패키지, 라이브러리를 이제 Dockerfile에 적었으니 **"내가 정한 빌드"**가 됐다.
- 하지만 빌드 칸은 **여전히 두 번** 나온다. staging 머지 때 한 번, main 머지 때 한 번 Cloud Build가 새로 만든다. 그사이 `apt-get`이나 `pip`이 새 패키지 버전을 받으면 **두 이미지의 내용이 달라질 수 있다.**
- `sha256:`으로 시작하는 값은 **이미지 다이제스트**(이미지 내용으로 계산한 고유한 값)다. 두 값을 다르게 그린 건 따로 만든 두 이미지가 다를 수 있다는 뜻이다.

---

# 2부. 핵심 개념 정리

**소스 배포와 buildpacks**
: 소스 배포는 저장소 코드를 그대로 올리면 Cloud Run이 이미지를 만들어 주는 방식이다. buildpacks는 `.python-version`, `requirements.txt`, `Procfile`을 보고 이미지를 자동으로 만든다. 편하지만 **코드에 적혀 있지 않은 시스템 패키지는 알 수 없다.**

**시스템 패키지와 래퍼 라이브러리**
: 시스템 패키지는 pip로 설치하는 라이브러리와 달리 운영체제에 따로 설치하는 프로그램이다. pytesseract처럼 운영체제의 프로그램을 불러 쓰는 래퍼 라이브러리는, 프로그램이 없으면 실행할 때 실패한다.

**로그로 원인 찾기**
: 화면 안내에는 결과만 보인다. Cloud Run 로그에서 심각도 "오류"로 거르고 같은 시각의 오류 줄과 요청 상태 코드(`POST /api/ocr 500`)를 본다. 앱이 요청 때만 프로그램을 부르면 배포는 성공으로 보인다.

**이미지와 컨테이너**
: 이미지는 실행에 필요한 것을 묶은 파일이고 한 번 만들면 바뀌지 않는다. 컨테이너는 그 이미지를 실행한 것이다. 컨테이너마다 메모리, 파일 변경, 네트워크가 따로 있다. 컨테이너를 지우면 변경도 사라진다. Cloud Run의 리비전(이미지 + 설정)과 인스턴스(실행 중인 컨테이너)가 같은 구조다.

**포트 연결과 PORT 환경변수**
: `-p 바깥:안쪽`으로 내 컴퓨터 포트를 컨테이너 안 포트에 잇는다. 안쪽 포트는 같아도 되고 바깥 포트만 겹치지 않으면 된다. Cloud Run은 PORT 환경변수(기본 8080)로 안쪽 포트를 알려 주므로 CMD에서 `${PORT:-8080}`을 쓴다.

**Dockerfile과 검토 체크리스트**
: 실행 환경을 처음부터 끝까지 적은 파일이다(FROM, RUN, WORKDIR, COPY, USER, CMD). 버전 고정, 시스템 패키지 설치, `.dockerignore`에 `.env`가 들어 있는지, PORT 환경변수, non-root 사용자의 다섯 가지로 검토한다. 판단은 사람이 정해 요청문에 적는다.

**레이어와 레이어 캐시**
: Dockerfile 한 줄이 만든 파일 변경 묶음이 레이어다. 바뀌지 않은 줄은 이전 레이어를 다시 쓰고 처음 바뀐 줄부터 새로 만든다. 그래서 오래 걸리는 설치를 위에, 자주 바뀌는 코드 복사를 아래에 두고 `requirements.txt`를 먼저 복사한다.

**시크릿은 실행할 때 건넨다**
: 이미지에 든 값은 누구나 꺼낼 수 있다. `.dockerignore`로 `.env`를 빼고 `--env-file`(로컬)이나 Secret Manager(Cloud Run)로 실행할 때 건넨다. 같은 이미지를 키만 바꿔 쓸 수 있고 이미지가 나가도 키는 따라가지 않는다.

**`--clear-base-image`와 두 번 걸러지는 파일**
: buildpacks로 배포했던 서비스에는 자동 베이스 이미지 업데이트 기록이 남아 있다. 이 옵션은 그 기록을 지운다. 없으면 Dockerfile 배포가 멈춘다. 업로드 때는 `.gcloudignore`, 빌드 때는 `.dockerignore`가 파일을 거르므로 두 곳 모두 확인한다.

**이미지 ID와 두 번 빌드 문제**
: 이미지 ID와 다이제스트는 이미지 내용으로 계산한 고유값이다. 같은 Dockerfile로 따로 빌드해도 ID가 다르고 시간이 지나면 패키지 버전까지 달라질 수 있다. 그래서 "staging에서 확인한 이미지 = production에 나간 이미지"를 보장하려면 **한 번만 빌드해 두 환경에 보내야** 한다.

---

# 3부. 용어 정리

### OCR과 시스템 패키지

| 용어 | 뜻 |
|---|---|
| OCR (광학 문자 인식) | 사진 속 글자를 읽는 기능 |
| `OCR_ENABLED` | OCR 기능을 켜고 끄는 환경변수. 기본값 꺼짐 |
| tesseract | 운영체제에 설치하는 글자 인식 프로그램. 한국어는 언어 데이터 `kor`가 필요 |
| pytesseract | tesseract를 불러 쓰는 Python 래퍼 라이브러리 |
| 래퍼 라이브러리 (wrapper) | 직접 기능을 하지 않고 다른 프로그램을 불러 쓰는 라이브러리 |
| 시스템 패키지 (system package) | 운영체제에 따로 설치하는 프로그램 |
| `tesseract-ocr` / `tesseract-ocr-kor` | Debian 패키지 이름: 프로그램 / 한국어 데이터 |
| `tesseract-lang` | Homebrew의 tesseract 언어 데이터 패키지 |
| apt-get | Debian의 패키지 관리자 |
| Path (환경 변수) | 프로그램을 찾는 폴더 목록 |
| sudo / root 권한 | 운영체제 전체를 바꿀 수 있는 최고 권한 |

### Docker 기본

| 용어 | 뜻 |
|---|---|
| 이미지 (image) | 실행에 필요한 것을 묶은, 바뀌지 않는 파일 |
| 컨테이너 (container) | 이미지를 실행한 것. 메모리, 파일 변경, 네트워크를 따로 가진다 |
| Docker Desktop | macOS·Windows에서 컨테이너를 실행하게 해 주는 프로그램 |
| 데몬 (daemon) | 실제로 이미지를 만들고 컨테이너를 실행하는 프로그램 |
| WSL 2 | Windows 안에서 리눅스를 실행하는 기능 |
| Docker Hub | Docker 이미지 저장소. 로그인하지 않으면 내려받기 횟수 제한에 걸리기 쉽다 |
| 태그 (tag) | 같은 이름의 이미지 중 어느 것인지 가리키는 이름 |
| 베이스 이미지 (base image) | Dockerfile이 출발점으로 삼는 이미지 |
| slim / bookworm | 작은 버전 / Debian bookworm 기반 |
| 이미지 ID | 이미지 내용으로 계산한 값. 내용이 조금이라도 다르면 달라진다 |
| 이미지 다이제스트 (digest) | 이미지 내용으로 계산한 고유한 값 (`sha256:…`) |
| DISK USAGE / CONTENT SIZE | 내 컴퓨터에서 차지하는 크기 / 압축한 크기(업로드 크기에 가까움) |
| CPU 아키텍처 | amd64, arm64처럼 CPU가 실행할 수 있는 명령 형식 |

### 포트

| 용어 | 뜻 |
|---|---|
| 포트 (port) | 들어온 연결을 어느 프로그램에 줄지 정하는 번호 |
| `-p 바깥:안쪽` | 내 컴퓨터 포트를 컨테이너 안 포트에 잇는 옵션 |
| `port is already allocated` | 이미 쓰고 있는 바깥 포트로 컨테이너를 띄울 때의 오류 |
| PORT 환경변수 | Cloud Run이 요청을 보낼 컨테이너 안 포트를 알려 주는 값 (기본 8080) |
| 리슨 (listen) | 포트를 열고 요청이 들어오기를 기다리는 것 |

### Dockerfile

| 용어 | 뜻 |
|---|---|
| Dockerfile | 실행 환경(베이스 이미지, 패키지, 코드 위치, 실행 사용자, 시작 명령)을 적은 파일 |
| `FROM` | 베이스 이미지 |
| `RUN` | 빌드 중에 명령 실행 |
| `WORKDIR` | 작업 폴더 |
| `COPY` | 파일 복사 |
| `USER` | 실행 사용자 |
| `CMD` | 컨테이너가 시작할 때 실행할 명령 |
| non-root 사용자 | root 권한이 없는 일반 사용자 (`appuser`) |
| `exec` (CMD 안) | 셸 대신 uvicorn을 첫 프로세스로 실행해 종료 신호를 직접 받게 함 |
| `${PORT:-8080}` | PORT 값이 있으면 그 값, 없으면 8080 |
| 레이어 (layer) | Dockerfile 줄 하나가 만든 파일 변경 묶음 |
| 레이어 캐시 (layer cache) | 바뀌지 않은 줄의 이전 레이어를 다시 쓰는 것. 빌드 로그에 `CACHED` |

### ignore 파일

| 파일 | 언제 거르나 | 하위 폴더 |
|---|---|---|
| `.gitignore` | 커밋할 때 | 저절로 적용된다 |
| `.gcloudignore` | 소스 배포가 코드를 올릴 때 | |
| `.dockerignore` | 빌드 때 `COPY . .`에서 | **저절로 안 된다.** `**/__pycache__/`처럼 `**/`를 붙인다 |

### docker 명령과 옵션

| 명령 / 옵션 | 뜻 |
|---|---|
| `docker build -t 이름:태그 .` | 현재 폴더의 Dockerfile로 이미지 빌드 |
| `docker run --rm` | 실행이 끝나면 컨테이너를 지운다 |
| `docker run -d` | 뒤에서 실행하고 터미널을 바로 돌려준다 |
| `docker run --name` | 컨테이너에 이름을 붙인다 |
| `--env-file` / `-e` | `.env` 값을 환경변수로 넘김(따옴표를 지우지 않음) / 환경변수 하나를 직접 건넴 |
| `docker ps` | 실행 중인 컨테이너와 포트 |
| `docker exec` | 실행 중인 컨테이너 안에서 명령 실행 |
| `docker rm` / `docker rm -f` | 컨테이너 삭제 / 실행 중이어도 강제 삭제 |
| `docker rmi` | 이미지 삭제 |
| `docker stop` | 컨테이너 멈추기 |
| `--no-cache` | 레이어 캐시 없이 빌드 |
| `--entrypoint` | 컨테이너 시작 프로그램을 바꿔 실행 |

### Cloud Run과 배포

| 용어 | 뜻 |
|---|---|
| 소스 배포 (source deploy) | 저장소 코드를 올려 Cloud Run이 이미지를 만들게 하는 방식 |
| buildpacks | 소스 코드를 보고 이미지를 자동으로 만드는 도구 |
| `--update-env-vars` / `--set-env-vars` | 환경변수를 추가·합침 / **기존 환경변수를 지우고** 새로 설정 |
| 자동 베이스 이미지 업데이트 | Google 관리 베이스 이미지에 보안 패치를 자동 적용 (buildpacks 전용) |
| `--clear-base-image` | 서비스에 남은 베이스 이미지 기록을 지우는 옵션 |
| 배포 파이프라인 | 코드가 사용자에게 가기까지 거치는 단계를 이어 놓은 것 |

---

# 4부. 실습 정리

전체 흐름은 이렇다.

```text
시작 상태 확인 → 로컬에 tesseract 설치 → 로컬에서 OCR 성공
 → staging에서만 OCR 켜기 → 실패 → 로그로 원인 확인
 → Docker 기초: python 이미지 실행, 컨테이너별 파일, 포트 연결
 → Dockerfile·.dockerignore 작성 → 체크리스트 검토
 → 로컬 빌드·실행 → 이미지 안 들여다보기 → 레이어 캐시 확인
 → deploy.yml에 --clear-base-image → staging PR·머지 → 빌드 기록 확인 → OCR 성공
 → production PR·승인 → 배포 완료 후 OCR 켜기
```

## 실습 1. 로컬에서는 되고 서버에서는 안 되는 것 확인하기

**시작 상태 확인**

```bash
gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"
gh variable list
ls .github/workflows/ .env
gh api repos/{owner}/{repo}/environments --jq ".environments[].name"
git ls-remote --heads origin staging
gcloud run services describe friend-agent-staging --region us-central1 --format "value(status.url)"
```

staging 주소에 테스트 환경 배너가 보이면 준비가 끝난 것이다.

**로컬에 tesseract 설치**

```bash
# macOS
brew install tesseract tesseract-lang
tesseract --list-langs        # kor 가 있어야 한국어를 읽는다
```

Windows는 UB Mannheim 설치 파일(64비트)에서 Additional language data의 **Korean**에 체크하고 설치 폴더(`C:\Program Files\Tesseract-OCR`)를 사용자 Path에 넣은 뒤 터미널을 다시 연다.

**로컬에서 OCR 켜고 실행**

```bash
# .env 에 OCR_ENABLED=true 를 추가한 뒤
uvicorn app.main:app --port 8080
```

입력창 왼쪽의 📷 버튼으로 `data/samples/schedule.png`를 보내면 "사진에서 읽은 글이야"로 시작하는 문장과 일정 세 줄이 입력창에 들어온다. 보내면 일정 하나가 약속으로 저장된다.

**staging에서만 켜기**

```bash
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars OCR_ENABLED=true
```

- 반드시 **`--update-env-vars`**를 쓴다. `--set-env-vars`는 기존 환경변수를 지워서 ENV 같은 다른 값이 사라진다.
- 같은 사진을 보내면 "사진에서 글자를 읽는 프로그램이 서버에 없습니다"라는 안내가 뜬다.

**로그에서 원인 찾기**: Cloud Run > `friend-agent-staging` > 모니터링 가능성 > 로그 → 심각도 "오류" → 사진을 보낸 시각의 `tesseract 프로그램을 찾을 수 없습니다` 줄과 `POST /api/ocr 500`을 확인한다.

## 실습 2. Docker 기초

**설치 확인** (Docker Desktop을 켠 상태에서)

```bash
docker --version
docker info          # 데몬에 연결 못 하면 Docker Desktop이 꺼져 있는 것
```

Docker Desktop을 처음 실행하면 Docker Hub 계정으로 로그인한다. 강의실처럼 여러 사람이 같은 인터넷 주소를 쓰면 로그인하지 않은 내려받기가 횟수 제한에 금방 걸린다.

**공식 Python 이미지에도 tesseract는 없다**

```bash
docker run --rm python:3.13-slim-bookworm python --version
docker run --rm python:3.13-slim-bookworm sh -c "command -v tesseract || echo 'tesseract 없음'"
```

**컨테이너마다 파일 변경이 따로 남는다**

```bash
docker run --name note-a python:3.13-slim-bookworm sh -c "echo 메모 > /tmp/note.txt && cat /tmp/note.txt"   # 메모
docker run --rm python:3.13-slim-bookworm sh -c "cat /tmp/note.txt || echo '파일 없음'"                    # 파일 없음
docker rm note-a       # 지우는 대상이 컨테이너인지 확인하고
```

Docker Desktop의 이미지 화면에는 `python:3.13-slim-bookworm` 한 줄, 컨테이너 화면에는 `note-a`가 보인다. `--rm`으로 실행한 컨테이너는 이미 지워졌다.

**포트로 컨테이너에 요청 보내기**

```bash
docker run -d --name web-a -p 9000:8000 python:3.13-slim-bookworm python -m http.server 8000
docker run -d --name web-b -p 9001:8000 python:3.13-slim-bookworm python -m http.server 8000
docker ps                                                     # 9000->8000, 9001->8000
docker run -d --name web-c -p 9000:8000 python:3.13-slim-bookworm python -m http.server 8000   # port is already allocated
docker rm -f web-a web-b web-c
```

| 주소 | 결과 |
|---|---|
| `http://localhost:9000` | 열린다 (web-a) |
| `http://localhost:9001` | 열린다 (web-b) |
| `http://localhost:8000` | **안 열린다.** 컨테이너 안 8000번은 내 컴퓨터 8000번과 이어져 있지 않다 |

## 실습 3. Dockerfile 쓰고 검토하기

```bash
git switch -c add-dockerfile
cp starter/Dockerfile Dockerfile
cp starter/dockerignore .dockerignore
```

에이전트에게 맡긴다면 요청문에 이 내용을 직접 적는다.

- 베이스 이미지는 `python:3.13-slim-bookworm`으로 고정
- `tesseract-ocr`, `tesseract-ocr-kor` 설치, 설치 뒤 패키지 목록 캐시는 지우기
- `requirements.txt`를 코드보다 먼저 복사해서 라이브러리 설치
- non-root 사용자로 실행
- 시작 명령은 PORT 환경변수의 포트로 `uvicorn app.main:app` 실행(없으면 8080). `sh -c`로 감싸면 `exec`를 붙이기
- `.dockerignore`에 `.env`, `.venv`, `.git`, `tests`, `docs` 등
- "다 쓰면 줄마다 무엇을 하는지 설명해 줘"

다 쓰면 1부 6절의 **체크리스트 다섯 가지**로 검토한다.

## 실습 4. 로컬에서 컨테이너로 실행하기

```bash
docker build -t friend-agent:local .
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local
```

- `Uvicorn running on http://0.0.0.0:8080`이 나오면 `http://localhost:8080`에서 사진을 보낸다. 이번에는 **이미지 안의 tesseract**가 읽는다. 로컬 tesseract에 한국어 데이터가 없던 사람도 한국어가 그대로 읽힌다.
- 로컬에 직접 띄운 서비스가 8080을 쓰고 있으면 먼저 끈다.
- `.env` 값은 **따옴표 없이** 적혀 있어야 한다. `--env-file`은 따옴표를 지우지 않는다.

**이미지 안 들여다보기** (새 터미널에서. 명령 끝에 다른 명령을 붙이면 CMD 대신 그 명령이 실행된다)

```bash
docker run --rm friend-agent:local ls -a /app       # .env, tests, docs 가 없어야 한다
docker run --rm friend-agent:local ls -a /app/app   # __pycache__ 가 없어야 한다
docker run --rm friend-agent:local whoami           # appuser
docker image ls friend-agent:local                  # 400~500MB 안팎 (DISK USAGE 기준)
```

| 보이면 | 원인과 조치 |
|---|---|
| `.env` | `.dockerignore`를 고치고 다시 빌드한다. 그 이미지는 다른 곳에 올리지 말고 지운다 |
| `__pycache__` | `.dockerignore`의 캐시 줄이 맨 위 폴더에만 적용됐다. `**/__pycache__/`로 고친다 |
| `root` | `USER` 줄이 빠졌다 |

`.env.example`은 키가 없는 예시 파일이라 있어도 괜찮다.

**레이어 캐시 확인**

```bash
docker build -t friend-agent:local .   # 아무것도 안 바꾸고 → 단계마다 CACHED, 몇 초
# README.md 끝에 빈 줄 하나를 더한 뒤
docker build -t friend-agent:local .   # COPY . . 부터만 새로 실행, apt-get·pip 은 CACHED
git restore README.md
```

**정리**: Ctrl+C로 멈춘다. `--rm`으로 띄웠으니 컨테이너도 함께 지워진다. Ctrl+C로 안 멈추면 CMD에 `exec`가 빠진 것이다. `docker ps`로 ID를 보고 `docker stop <ID>`로 멈춘 뒤 CMD 줄을 고친다.

## 실습 5. staging과 production에 다시 배포하기

**`deploy.yml`의 `flags:` 줄 끝에 `--clear-base-image` 추가**

```yaml
flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }} --clear-base-image
```

**커밋하고 staging에 PR**

```bash
git --no-pager diff .github/workflows/deploy.yml     # 바뀐 것이 flags 끝 한 단어뿐인지
git add Dockerfile .dockerignore .github/workflows/deploy.yml
git commit -m "Dockerfile로 실행 환경 정하기"
git push -u origin add-dockerfile
gh pr create --base staging --title "Dockerfile 추가" --body "tesseract와 한국어 데이터를 포함한 실행 환경"
gh pr checks --watch && gh pr merge --merge
```

커밋 대상이 **세 파일뿐인지**, `.env`가 들어 있지 않은지, 강제 푸시 옵션이 없는지 본다.

**빌드 기록에서 Dockerfile이 쓰였는지 확인**

| 어디서 | 확인할 것 |
|---|---|
| GitHub Actions 탭 | staging 배포 성공 |
| Cloud Build > 기록 > 최근 빌드 로그 | `FROM python:3.13-slim-bookworm` 단계와 `apt-get install tesseract-ocr tesseract-ocr-kor` 단계 |
| Cloud Run > `friend-agent-staging` > 업데이트 기록 탭 | 새 리비전이 트래픽 100% |
| staging 화면 | 같은 사진을 보내면 일정 세 줄이 입력창에 들어온다 |
| staging 로그 | tesseract 오류 대신 `사진 글자 읽기` 정보 줄 |

빌드 방식에 따라 로그 앞부분이 `Step 1/9 : FROM …`이나 `[1/7] FROM docker.io/library/…`처럼 다르게 찍힌다.

**production 배포와 기능 켜기**

```bash
gh pr create --base main --head staging --title "Dockerfile로 실행 환경 정하기" --body "staging에서 OCR 확인"
gh pr checks staging --watch && gh pr merge staging --merge
# Actions 탭에서 production 배포를 승인하고, 배포가 끝난 뒤
gcloud run services update friend-agent --region us-central1 --update-env-vars OCR_ENABLED=true
```

- `gh pr checks staging`처럼 **브랜치 이름**을 줘야 지금 브랜치가 아니라 staging → main PR을 고른다.
- **배포가 끝난 뒤에** 켠다. 먼저 켜면 tesseract가 없는 예전 이미지에서 사진 버튼이 먼저 보인다.
- 로컬 컨테이너, staging, production에서 같은 사진이 같은 결과로 읽히면 성공이다. 다만 세 곳의 이미지는 **각각 따로 만든 것**이다.

## 실습 6. 추가 과제

**과제 1. 실행 중인 컨테이너 들여다보기 (기본)**

```bash
docker run -d --name friend-agent-test -p 8080:8080 --env-file .env friend-agent:local
docker exec friend-agent-test whoami    # appuser
docker exec friend-agent-test pwd       # /app
docker exec friend-agent-test ls
# 브라우저에서 캐릭터와 대화한 뒤, 지우고 다시 띄운다
docker rm -f friend-agent-test
docker run -d --name friend-agent-test -p 8080:8080 --env-file .env friend-agent:local
# 방금 나눈 대화가 없다
docker rm -f friend-agent-test
```

대화는 컨테이너 메모리에 있었다. 컨테이너는 실행할 때마다 이미지에서 새로 시작한다. Cloud Run에서 새 리비전마다 대화가 사라지는 것도 같은 이유다.

**과제 2. 같은 Dockerfile로 두 번 빌드하기 (중간)**

```bash
docker build --no-cache -t friend-agent:try-a .
docker build --no-cache -t friend-agent:try-b .
docker image inspect --format "{{.Id}}" friend-agent:try-a friend-agent:try-b
diff <(docker run --rm --entrypoint pip friend-agent:try-a freeze) <(docker run --rm --entrypoint pip friend-agent:try-b freeze) && echo "패키지 목록 같음"
docker rmi friend-agent:try-a friend-agent:try-b
```

- 두 이미지의 **ID는 다르게** 나온다. 몇 분 사이라면 패키지 목록은 같을 가능성이 높다. 하지만 빌드 중 만들어지는 파일과 시각이 달라 이미지 전체는 같지 않다. 며칠 간격이면 패키지 목록까지 달라질 수 있다.
- `diff <(...)`는 macOS·Linux 셸 전용이다. PowerShell에서는 에이전트에게 비교를 맡긴다.

**과제 3. 시스템 패키지가 필요한 기능 하나 더 붙이기 (도전)**

| 기능 예시 | 필요한 시스템 패키지 |
|---|---|
| PDF 공지문에서 글자 읽기 | poppler |
| 아이폰 사진(HEIC) 받기 | libheif |
| 음성 메모 변환 전 소리 파일 변환 | ffmpeg |
| 사진 속 QR 코드 읽기 | zbar |

OCR에서 밟은 순서를 그대로 따른다: 필요한 시스템 패키지 파악 → 로컬 설치·동작 확인 → Dockerfile에 무엇을 더할지 **스스로 정하고** 체크리스트로 검토 → 로컬 컨테이너 확인 → staging 확인. 같은 입력이 로컬, 로컬 컨테이너, staging 세 곳에서 같은 결과를 내면 완료다.

## 명령어 한 장 요약

```bash
# 설치·확인
brew install tesseract tesseract-lang && tesseract --list-langs
docker --version && docker info

# Cloud Run 환경변수 추가 (기존 값 유지)
gcloud run services update <서비스> --region us-central1 --update-env-vars OCR_ENABLED=true

# 빌드와 실행
docker build -t friend-agent:local .
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local

# 이미지 안 확인
docker run --rm friend-agent:local ls -a /app
docker run --rm friend-agent:local whoami
docker image ls friend-agent:local

# 컨테이너 관리
docker ps
docker exec <이름> <명령>
docker rm -f <이름>
docker rmi <이미지>

# 배포
git add Dockerfile .dockerignore .github/workflows/deploy.yml
gh pr create --base staging ...
gh pr checks --watch && gh pr merge --merge
gh pr create --base main --head staging ...
gh pr checks staging --watch && gh pr merge staging --merge
```

---

# 5부. 복습 질문과 남은 빈칸

## 복습 질문

**Q1.** staging에서 OCR이 실패했는데 배포 자체는 성공했고 다른 대화 기능도 정상이었다. 왜일까?

<details><summary>답</summary>
앱은 시작할 때 tesseract를 찾지 않고 사진 요청을 처리할 때 부르기 때문이다. 서비스는 정상으로 시작했으니 배포는 성공했다.
</details>

**Q2.** CI 테스트는 왜 이 문제를 잡지 못했나?

<details><summary>답</summary>
OCR 테스트는 기능이 꺼져 있을 때 거절하는지만 확인했다. 그리고 테스트가 도는 GitHub 러너와 staging 이미지는 서로 다른 실행 환경이라 러너에서 통과해도 staging 이미지에 tesseract가 있다는 뜻이 아니다.
</details>

**Q3.** 같은 이미지로 컨테이너 두 개를 띄우고 첫 컨테이너에서 `/tmp/note.txt`를 만들었다. 둘째 컨테이너에서 읽으면?

<details><summary>답</summary>
보이지 않는다. 파일 변경은 첫 컨테이너에만 있다.
</details>

**Q4.** `docker run -p 9000:8080 friend-agent:local`로 띄웠다. 브라우저에서 열 주소는?

<details><summary>답</summary>
<code>http://localhost:9000</code>이다. 앞 숫자가 내 컴퓨터 포트다.
</details>

**Q5.** 에이전트가 쓴 Dockerfile이 `FROM python:latest`로 시작하고, `apt-get` 줄이 없고, 마지막 줄이 `--port 8000`으로 고정돼 있고, `USER` 줄이 없다. `.dockerignore`에는 `.venv`와 `.git`만 있다. 무엇이 문제인가?

<details><summary>답</summary>
<ul>
<li><code>latest</code>: 새 Python 버전이 들어와 결과가 달라질 수 있다.</li>
<li>tesseract 설치 없음: 서버에서 OCR이 실패한다.</li>
<li>포트 8000 고정: Cloud Run은 PORT(8080)로 요청을 보내므로 시작에 실패한다.</li>
<li><code>USER</code> 없음: root로 실행돼 문제가 생겼을 때 할 수 있는 일이 커진다.</li>
<li><code>.env</code> 미제외: <code>COPY . .</code>이 API 키를 이미지에 넣는다. tests, docs도 빠지지 않는다.</li>
</ul>
</details>

**Q6.** `--env-file .env`로 키를 건네는 방식과 Dockerfile에 `COPY .env .`를 넣는 방식의 차이는?

<details><summary>답</summary>
실행할 때 건네면 이미지를 다른 곳에 올려도 키는 따라가지 않고 같은 이미지를 키만 바꿔 쓸 수 있다. <code>COPY</code>로 넣으면 이미지를 받은 누구나 키를 꺼낼 수 있다.
</details>

**Q7.** Dockerfile을 커밋했는데 staging 빌드 로그에 tesseract 설치 단계가 없고 OCR도 여전히 실패한다. 가장 먼저 볼 곳은?

<details><summary>답</summary>
Dockerfile의 이름과 위치, 그리고 <code>.gcloudignore</code>가 Dockerfile을 빼고 있지 않은지를 먼저 본다. 설치 단계가 없다는 건 Dockerfile로 빌드되지 않았다는 뜻이다.
</details>

**Q8.** 과제 3에서 Dockerfile에 필요한 줄을 빠뜨렸다면, 로컬 환경, 로컬 컨테이너, staging 중 어디서 처음 문제가 드러날까?

<details><summary>답</summary>
로컬 컨테이너에서 처음 드러난다. 로컬 환경에는 직접 설치했으니 통과하고, 그 프로그램이 없는 이미지로 처음 실행하는 곳이 로컬 컨테이너다. 그래서 서버에 올리기 전에 로컬 컨테이너로 먼저 확인한다.
</details>

## 꼭 가져갈 것

1. "내 컴퓨터에서는 되는데"의 원인은 코드가 아니라 **실행 환경**일 수 있다. 로컬에 직접 설치한 시스템 패키지는 저장소에 기록되지 않는다.
2. 원인을 찾을 때는 화면보다 **로그의 오류 줄**을 본다.
3. 이미지는 바뀌지 않는 묶음이다. 컨테이너는 그 이미지를 실행한 것으로, 매번 이미지에서 새로 시작한다.
4. Dockerfile 검토 다섯 가지: **버전 고정, 시스템 패키지, `.dockerignore`의 `.env`, PORT 환경변수, non-root.**
5. 오래 걸리는 설치를 위에 두고 자주 바뀌는 코드 복사를 아래에 둔다. `requirements.txt`는 코드보다 먼저 복사한다.
6. 키는 **실행할 때 건네고** 이미지에는 넣지 않는다. `.gcloudignore`와 `.dockerignore` 두 곳에서 `.env`를 뺀다.
7. 소스 배포는 Dockerfile이 있으면 그걸로 빌드한다. buildpacks로 배포했던 서비스에는 `--clear-base-image`가 필요하다.
8. 같은 Dockerfile이라도 **따로 빌드한 이미지는 다르다.**

## 다음 노드로 넘긴 빈칸

실행 환경은 이제 Dockerfile 한 파일에 적혀 있고, 로컬 컨테이너와 staging과 production이 같은 사진을 같은 결과로 읽는다. 그래도 남은 것이 있다.

| 남은 빈칸 | 왜 문제인가 |
|---|---|
| staging과 production에서 이미지를 **따로 두 번** 빌드한다 | 확인한 이미지와 나간 이미지가 같다고 말할 수 없다 |
| 이미지 이름을 Cloud Build가 자동으로 붙인다 | production에서 도는 이미지가 어느 커밋으로 만든 것인지 바로 알기 어렵다 |
| 배포마다 100MB 남짓(압축)의 이미지가 쌓인다 | 저장 공간을 아직 관리하지 않는다 |

{% endraw %}

**이미지를 한 번만 만들어 두 환경에 보내고, 커밋 SHA로 태그를 붙이고, 오래된 이미지를 정리하는 일**은 [7번 노드: 한 번 만든 이미지로 배포하기]({{ site.baseurl }}{% post_url 2026-12-07-day-55 %})로 이어진다.
