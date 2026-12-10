---
layout: post
title: "[모듈 정리] AI 서비스 인 프로덕션 코드·명령어 모음: 1~9번 노드를 한 페이지에서 찾기"
date: 2026-12-10 00:00:04 +0900
categories: [일지]
tags: [정리, 클라우드, 배포, 치트시트]
---

> 모듈 전체 흐름: [AI 서비스 인 프로덕션 모듈 총정리]({{ site.baseurl }}{% post_url 2026-12-10-production-summary %}) · 노드 정리: [2번 Google Cloud 첫 배포]({{ site.baseurl }}{% post_url 2026-12-10-gcp-first-deploy %}) · [4번 GitHub Actions 자동 배포]({{ site.baseurl }}{% post_url 2026-12-10-github-actions-deploy %}) · [6번 Dockerfile]({{ site.baseurl }}{% post_url 2026-12-05-dockerfile-summary %})

## 들어가며

모듈을 따라가면서 친 명령어와 만든 파일이 노드마다 흩어져 있다. 실습을 다시 하거나 내 프로젝트에 옮겨 쓸 때마다 "그 명령이 몇 번 노드에 있었지?"를 찾느라 시간이 걸렸다. 그래서 이 글에는 설명을 거의 빼고 **바로 복사해서 쓸 수 있는 명령과 코드**만 모았다. 각 명령이 왜 필요한지는 노드 정리 글에 적어 두었다.

읽는 법은 다음과 같다.

- 꺾쇠로 감싼 값(`<PROJECT_ID>`, `<PROJECT_NUMBER>`, `<SERVICE_URL>` 등)은 내 값으로 바꿔 쓴다.
- 리전은 모듈 전체에서 `us-central1`을 쓴다.
- 서비스 이름은 production이 `friend-agent`, staging이 `friend-agent-staging`이다. 2번 노드의 연습용 앱은 `hello`다.
- 주석의 `# Windows:`, `# PowerShell:`은 macOS/Linux 명령과 다른 경우에만 적었다.

글은 네 부분으로 나뉜다. 1부는 "지금 이걸 하고 싶다"에서 명령을 바로 찾는 색인이다. 2부는 노드 순서대로 명령을 모은 것이다. 3부는 실습에서 만든 코드 파일(앱, 워크플로, Dockerfile, Nginx 설정)이고, 4부는 실행하기 전에 한 번 더 확인해야 하는 명령이다.

---

{% raw %}

# 1부. 하고 싶은 일로 찾기

| 하고 싶은 일 | 명령 | 노드 |
|---|---|---|
| 지금 계정·프로젝트·리전 확인 | `gcloud config list` | 2 |
| 서비스 주소 확인 | `gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"` | 3 |
| 처음 배포 (소스 배포) | `gcloud run deploy friend-agent --source . --region us-central1 --allow-unauthenticated` | 2 |
| 리비전 목록 보기 | `gcloud run revisions list --service friend-agent --region us-central1` | 2, 3 |
| 이전 리비전으로 롤백 | `gcloud run services update-traffic friend-agent --region us-central1 --to-revisions <이전 리비전>=100` | 2, 3, 9 |
| 트래픽을 최신 리비전으로 되돌리기 | `gcloud run services update-traffic friend-agent --region us-central1 --to-latest` | 2, 3, 9 |
| 지금 트래픽 상태 보기 | `gcloud run services describe friend-agent-staging --region us-central1 --format "yaml(status.traffic)"` | 9 |
| 최근 로그 20줄 | `gcloud run services logs read friend-agent --region us-central1 --limit 20` | 3 |
| 지난 1시간 오류 로그 | `gcloud logging read '... severity>=ERROR' --freshness 1h --limit 20` | 3 |
| 환경변수 추가 (기존 값 유지) | `gcloud run services update <서비스> --region us-central1 --update-env-vars KEY=VALUE` | 3, 6, 9 |
| 환경변수 제거 | `gcloud run services update <서비스> --region us-central1 --remove-env-vars KEY` | 3, 9 |
| 시크릿을 환경변수로 연결 | `gcloud run services update <서비스> --region us-central1 --update-secrets LLM_API_KEY=llm-api-key:latest` | 2 |
| 요청 타임아웃 바꾸기 | `gcloud run services update friend-agent --region us-central1 --timeout 300` | 3 |
| 인스턴스 수 제한 | `gcloud run services update friend-agent --region us-central1 --min-instances 0 --max-instances 2` | 3 |
| 테스트 실행 | `pytest -q` (서버와 같은 시간대로: `TZ=UTC pytest -q`) | 5 |
| PR 상태 체크 지켜보기 | `gh pr checks --watch` | 5, 6 |
| 실패한 워크플로 로그만 보기 | `gh run view <실행 번호> --log-failed` | 5 |
| 저장소 변수 목록 | `gh variable list` | 4, 5, 9 |
| 로컬에서 이미지 빌드·실행 | `docker build -t friend-agent:local .` → `docker run --rm -p 8080:8080 --env-file .env friend-agent:local` | 6 |
| 이미지 안 파일·사용자 확인 | `docker run --rm friend-agent:local ls -a /app` / `whoami` | 6, 7 |
| 리비전의 이미지 다이제스트 확인 | `gcloud run revisions describe <리비전> --region us-central1 --format "value(status.imageDigest)"` | 7 |
| 비공개 서비스 호출 | `curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" "$URL/version"` | 7 |
| 0% 배포 후 태그로 확인 (블루그린) | `--no-traffic --tag green` → `update-traffic --to-tags green=100` | 9 |
| 카나리 단계적 승격 | `update-traffic --to-tags green=10` → `50` → `100` | 9 |

---

# 2부. 노드별 명령 모음

## 1. AI 기능을 서비스로 설계하기

이 노드는 설계 실습이라 명령어가 없다. 대신 다른 기능을 설계할 때 다시 쓸 표와 프롬프트를 모았다.

```text
# 사용 맥락 표 (확인 못 한 칸은 "가정", 리서치로 확인하면 "리서치")
대상 사용자 | 필요한 시점 | 사용 중인 기기와 도구 | 결과를 받은 뒤의 다음 작업 | 현재 방식
```

```text
# 제공 채널 후보 비교표 (후보 1: 가장 빨리 써 보게 할 채널, 후보 2: 사용자가 늘면 옮겨 갈 채널)
사용자가 이미 쓰는 도구 안에서 끝나는가
사용자에게 새로 필요한 것 (계정, 설치)
직접 제어할 수 없는 것 (화면, 데이터 저장, 접근 범위)
첫 사용까지 걸리는 시간
```

```text
# 처리 방식 결정표
처리 방식 | 출력 형식(항목, 순서, 길이, 값 없을 때 표기) | 사용자가 보는 순서
```

```text
# 오류 대응표 (오류 세 가지)
오류 유형 | 영향도(낮음/중간/높음) | 대응 장치 | 사용자에게 보이는 문구(다음 할 일을 알려 주는 문장)
```

```text
# 인터뷰 질문 생성 프롬프트 (코딩 에이전트용)
<기능을 한 문장으로>를 <대상 사용자>가 쓴다고 하자.
이 사용자가 이 작업을 할 때의 기기와 도구, 결과를 받은 뒤의 다음 작업, 현재 방식과 걸리는 시간을 확인할 인터뷰 질문을 다섯 개 만들어 줘.
"이 기능을 쓰겠느냐"처럼 의견을 묻는 질문은 빼고, 최근에 실제로 한 행동을 묻는 질문으로 만들어 줘. 답은 지어내지 마.
```

## 2. Google Cloud에 처음 배포하기

**gcloud 설치 확인, 로그인, 기본 설정**

```bash
gcloud --version                                   # 설치 확인
gcloud init                                        # 로그인 + 프로젝트 선택 (직접 실행)
gcloud config set project <PROJECT_ID>             # 프로젝트 지정(이름이 아니라 ID)
gcloud config set run/region us-central1           # Cloud Run 기본 리전
gcloud auth list                                   # 로그인 계정(* = 활성)
gcloud config list                                 # 계정·프로젝트·리전 확인
```

**API 켜기와 빌드 권한**

```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
gcloud services list --enabled                     # 켜진 API 확인

gcloud projects describe <PROJECT_ID> --format="value(projectNumber)"   # 프로젝트 번호
gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" \
  --role="roles/run.builder"
```

**저장소 내려받기와 배포**

```bash
gh repo clone <내 GitHub 계정>/<저장소 이름>
git clone https://github.com/<내 GitHub 계정>/<저장소 이름>.git

gcloud run deploy hello --source . --region us-central1 --allow-unauthenticated          # my-hello/ 안에서
gcloud run deploy friend-agent --source . --region us-central1 --allow-unauthenticated   # 저장소 루트에서
```

**리비전과 트래픽**

```bash
gcloud run revisions list --service hello --region us-central1                                       # 리비전 목록
gcloud run services update-traffic hello --region us-central1 --to-revisions <REV1>=100              # 롤백
gcloud run services update-traffic hello --region us-central1 --to-revisions <REV1>=50,<REV2>=50     # 트래픽 분할
gcloud run services update-traffic hello --region us-central1 --to-latest                            # 최신으로 복귀

# 여러 번 요청해서 트래픽 분할 확인
for i in $(seq 1 10); do curl -s <SERVICE_URL>; echo; done
# PowerShell: 1..10 | ForEach-Object { (Invoke-WebRequest -UseBasicParsing <SERVICE_URL>).Content }
```

**로컬 실행과 키 숨기기 확인**

```bash
python -m venv .venv
source .venv/bin/activate                          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                               # Windows: copy .env.example .env (키는 편집기로 직접 입력)
uvicorn app.main:app --port 8080                   # http://localhost:8080
git status                                         # .env가 보이지 않아야 한다
grep -n "^.env$" .gitignore .gcloudignore          # 두 파일 모두 .env를 포함하는지
# PowerShell: Select-String -Pattern "^.env$" .gitignore, .gcloudignore
```

**시크릿 연결** (시크릿 값은 콘솔에서 직접 만든다)

```bash
gcloud secrets add-iam-policy-binding llm-api-key \
  --member="serviceAccount:<PROJECT_NUMBER>-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
gcloud run services update friend-agent --region us-central1 --update-secrets LLM_API_KEY=llm-api-key:latest
#   Gemini 키라면 끝에: --update-env-vars LLM_PROVIDER=gemini
#   버전을 고정하거나 바꿀 때: --update-secrets LLM_API_KEY=llm-api-key:2
```

**정리**

```bash
gcloud run services delete hello --region us-central1
gcloud artifacts packages delete hello --repository cloud-run-source-deploy --location us-central1
gcloud artifacts packages list --repository cloud-run-source-deploy --location us-central1
```

## 3. Cloud Run에서 AI 서비스 운영하기

**시작 상태 확인**

```bash
gcloud config list
gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"   # 서비스 URL
gcloud secrets describe llm-api-key --format "value(name)"                                    # 시크릿 존재 확인(값은 출력하지 않는다)
```

**타임아웃, 인스턴스, 로그**

```bash
gcloud run services update friend-agent --region us-central1 --timeout 3      # 3초로 줄여 끊김 재현
gcloud run services update friend-agent --region us-central1 --timeout 300    # 기본값으로 복구
gcloud run services update friend-agent --region us-central1 --min-instances 0 --max-instances 2

gcloud run services logs read friend-agent --region us-central1 --limit 20    # 최근 로그 20줄
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="friend-agent" AND severity>=ERROR' --freshness 1h --limit 20
```

**일부러 실패하는 배포와 복구**

```bash
gcloud run services update friend-agent --region us-central1 --update-env-vars LLM_PROVIDER=unknown
gcloud run services update friend-agent --region us-central1 --remove-env-vars LLM_PROVIDER
# (원래 값이 있었다면) --update-env-vars LLM_PROVIDER=gemini
```

**과제: 다시 배포와 롤백, 부하 테스트**

```bash
gcloud run revisions list --service friend-agent --region us-central1
gcloud run deploy friend-agent --source . --region us-central1
gcloud run services update-traffic friend-agent --region us-central1 --to-revisions <이전 리비전 이름>=100
gcloud run services update-traffic friend-agent --region us-central1 --to-latest

gcloud run services update load-test --region us-central1 --concurrency 80 --max-instances 3            # A
gcloud run services update load-test --region us-central1 --concurrency 1 --max-instances 20 --max 20   # B (서비스 전체 상한도 올림)
gcloud run services update load-test --region us-central1 --concurrency 1 --max-instances 3             # C
python load_test.py <서비스 URL>/slow 50                                                               # 동시 요청 50개
gcloud run services delete load-test --region us-central1
gcloud artifacts packages delete load-test --repository cloud-run-source-deploy --location us-central1
```

**로그 탐색기 쿼리** (필요한 줄만 골라 붙인다)

```text
resource.type="cloud_run_revision"
resource.labels.service_name="friend-agent"
severity>=ERROR
httpRequest.status>=500
httpRequest.status=404
httpRequest.latency>"3s"
resource.labels.revision_name="friend-agent-00007-xyz"
jsonPayload.message:"기억 정리"
```

**콘솔 위치**

- 서비스 목록: `https://console.cloud.google.com/run/services?project=<프로젝트 ID>`
- 로그 탐색기: `https://console.cloud.google.com/logs/query?project=<프로젝트 ID>`
- Cloud Run > friend-agent > 모니터링 가능성 > 측정항목 / 로그, 업데이트 기록(리비전 탭)

## 4. GitHub Actions로 자동 배포하기

**시작 상태 확인**

```bash
gcloud config list
git remote -v                            # 내 저장소 주소
gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"
gcloud secrets describe llm-api-key --format "value(name)"
```

**브랜치 → PR → 머지**

```bash
git switch main && git pull              # 최신 main에서 시작
git switch -c <브랜치 이름>
git add <파일> && git commit -m "<메시지>"
git push -u origin <브랜치 이름>
gh pr create --base main --title "<제목>" --body "<설명>"
gh pr view --web                         # PR을 브라우저로 열기
gh pr merge --merge --delete-branch      # 머지하고 작업 브랜치 삭제
```

**워크플로 실행 관찰과 되돌리기**

```bash
gh run watch                             # 진행 중인 실행을 끝까지 지켜보기
gh run list                              # 실행 목록
gh workflow run hello.yml                # workflow_dispatch 실행(Run workflow 버튼과 같다)
gh auth refresh -s workflow              # 워크플로 파일을 push할 권한(workflow scope) 추가

git commit -am "hello 워크플로 실패 확인"
git revert --no-edit HEAD                # 직전 커밋 되돌리기
```

**WIF 설정: 변수와 API**

```bash
PROJECT_ID=<PROJECT_ID>
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
REPO=<GitHub 계정>/<저장소 이름>
DEPLOYER=github-deployer@$PROJECT_ID.iam.gserviceaccount.com

gcloud services enable iam.googleapis.com cloudresourcemanager.googleapis.com iamcredentials.googleapis.com sts.googleapis.com --project $PROJECT_ID
```

**서비스 계정 세 개와 역할** (주석은 권한을 주는 범위다)

```bash
gcloud iam service-accounts create friend-agent-runtime --project $PROJECT_ID --display-name "friend-agent 실행용"
gcloud iam service-accounts create friend-agent-builder --project $PROJECT_ID --display-name "friend-agent 빌드용"
gcloud iam service-accounts create github-deployer --project $PROJECT_ID --display-name "GitHub Actions 배포용"

# 시크릿 하나
gcloud secrets add-iam-policy-binding llm-api-key --project $PROJECT_ID \
  --member "serviceAccount:friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com" --role roles/secretmanager.secretAccessor
# 프로젝트
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com" --role roles/run.builder
gcloud projects add-iam-policy-binding $PROJECT_ID --member "serviceAccount:$DEPLOYER" --role roles/run.sourceDeveloper
gcloud projects add-iam-policy-binding $PROJECT_ID --member "serviceAccount:$DEPLOYER" --role roles/serviceusage.serviceUsageConsumer
# 계정 하나
gcloud iam service-accounts add-iam-policy-binding friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com --project $PROJECT_ID \
  --member "serviceAccount:$DEPLOYER" --role roles/iam.serviceAccountUser
gcloud iam service-accounts add-iam-policy-binding friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com --project $PROJECT_ID \
  --member "serviceAccount:$DEPLOYER" --role roles/iam.serviceAccountUser
```

**WIF 풀, 공급자, 권한 연결**

```bash
gcloud iam workload-identity-pools create github --project $PROJECT_ID --location global --display-name "GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc friend-agent-repo --project $PROJECT_ID --location global \
  --workload-identity-pool github --display-name "friend-agent 저장소" \
  --issuer-uri "https://token.actions.githubusercontent.com" \
  --attribute-mapping "google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.repository_owner=assertion.repository_owner" \
  --attribute-condition "assertion.repository=='$REPO'"

gcloud iam service-accounts add-iam-policy-binding $DEPLOYER --project $PROJECT_ID --role roles/iam.workloadIdentityUser \
  --member "principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository/$REPO"
```

**저장소 변수 다섯 개와 배포 워크플로 넣기**

```bash
WIF_PROVIDER=$(gcloud iam workload-identity-pools providers describe friend-agent-repo --project $PROJECT_ID --location global --workload-identity-pool github --format 'value(name)')
gh variable set GCP_PROJECT_ID --body "$PROJECT_ID"
gh variable set WIF_PROVIDER --body "$WIF_PROVIDER"
gh variable set DEPLOY_SA --body "$DEPLOYER"
gh variable set RUNTIME_SA --body "friend-agent-runtime@$PROJECT_ID.iam.gserviceaccount.com"
gh variable set BUILD_SA --body "friend-agent-builder@$PROJECT_ID.iam.gserviceaccount.com"
gh variable list

mkdir -p .github/workflows
cp starter/workflows/deploy.yml .github/workflows/deploy.yml
```

**기본 서비스 계정의 시크릿 권한 회수와 사고 패치**

```bash
gcloud secrets remove-iam-policy-binding llm-api-key --project $PROJECT_ID \
  --member "serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com" --role roles/secretmanager.secretAccessor
gcloud secrets get-iam-policy llm-api-key --project $PROJECT_ID     # friend-agent-runtime 하나만 남아야 한다

git apply starter/incidents/rename-key.patch
git apply starter/incidents/reminder-timezone.patch
```

**감사 로그 쿼리** (로그 탐색기)

```text
protoPayload.serviceName="run.googleapis.com"
logName:"cloudaudit.googleapis.com%2Factivity"
```

## 5. CI 테스트와 staging 환경 만들기

**시작 상태 확인과 테스트**

```bash
gcloud run services describe friend-agent --region us-central1 --format "value(status.url)"
gh variable list                                          # 저장소 변수 5개 확인
gh run list --workflow deploy.yml --limit 1               # 최근 배포 실행 결과

pip install -r requirements.txt -r requirements-dev.txt   # 앱·개발용 의존성 설치
pytest -q                                                 # 테스트를 간단한 출력으로 실행
TZ=UTC pytest -q                                          # 서버와 같은 UTC로 실행(macOS/Linux)
```

**연습용 패치 적용과 되돌리기**

```bash
git switch -c try/timezone
git apply starter/incidents/reminder-timezone.patch       # 일부러 버그 넣기
git restore app/tools.py                                  # 변경 되돌리기
git switch -                                              # 직전 브랜치로
git branch -D try/timezone                                # 연습 브랜치 삭제
```

**PR 흐름**

```bash
gh pr create --base main --title "..." --body "..."
gh pr checks --watch                                      # 상태 체크를 끝까지 지켜보기
gh pr merge --merge --delete-branch                       # 머지하고 브랜치 삭제
gh pr merge --merge                                       # staging→main 머지(브랜치 유지)
gh pr close <브랜치> --delete-branch                       # PR 닫고 브랜치 삭제
gh run list --limit 3
gh run view <실행 번호> --log-failed                       # 실패한 단계 로그만
gh run watch
gh run view --web                                         # 실행을 브라우저로 열기(승인할 때)
```

**CI 워크플로와 staging 서비스**

```bash
cp starter/workflows/ci.yml .github/workflows/ci.yml
cp starter/workflows/deploy-envs.yml .github/workflows/deploy.yml   # 환경별 배포

gcloud secrets add-iam-policy-binding llm-api-key-staging \
  --member "serviceAccount:friend-agent-runtime@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role roles/secretmanager.secretAccessor

gcloud run deploy friend-agent-staging --source . --region us-central1 --allow-unauthenticated \
  --service-account friend-agent-runtime@<PROJECT_ID>.iam.gserviceaccount.com \
  --build-service-account projects/<PROJECT_ID>/serviceAccounts/friend-agent-builder@<PROJECT_ID>.iam.gserviceaccount.com \
  --update-secrets LLM_API_KEY=llm-api-key-staging:1 --set-env-vars ENV=staging \
  --min-instances 0 --max-instances 1
```

**GitHub 환경, 환경별 변수, staging 브랜치**

```bash
gh api -X PUT "repos/{owner}/{repo}/environments/staging"
MY_ID=$(gh api user --jq .id)
gh api -X PUT "repos/{owner}/{repo}/environments/production" --input - <<EOF
{"reviewers":[{"type":"User","id":$MY_ID}],"prevent_self_review":false}
EOF
gh variable set SERVICE --env staging --body friend-agent-staging
gh variable set ENV --env production --body production

git switch -c staging && git push -u origin staging
gh pr create --base main --head staging --title "staging 변경을 production 에 반영" --body "..."
gh run list --workflow deploy.yml --branch main --limit 1
```

**브랜치 보호와 웹훅 시크릿** (main, staging 각각 적용)

```bash
gh api -X PUT "repos/{owner}/{repo}/branches/main/protection" --input - <<'EOF'
{"required_status_checks": {"strict": false, "checks": [{"context": "test"}]},
 "enforce_admins": true,
 "required_pull_request_reviews": {"required_approving_review_count": 0},
 "restrictions": null}
EOF
git reset --hard origin/main                              # 거절된 커밋 지우기(main에서)

gh secret set DEPLOY_WEBHOOK_URL                          # 값은 대화형으로 입력(명령 기록에 남지 않는다)
gh secret list
```

## 6. Dockerfile로 실행 환경 정하기

**시작 상태 확인과 tesseract**

```bash
gh api repos/{owner}/{repo}/environments --jq ".environments[].name"    # GitHub 환경 이름
git ls-remote --heads origin staging                                     # 원격 staging 브랜치
gcloud run services describe friend-agent-staging --region us-central1 --format "value(status.url)"
cp .env.example .env

brew install tesseract tesseract-lang     # macOS
tesseract --list-langs                    # kor가 있어야 한다
tesseract --version                       # (Windows) Path 설정 확인
uvicorn app.main:app --port 8080

gcloud run services update friend-agent-staging --region us-central1 --update-env-vars OCR_ENABLED=true
gcloud run services update friend-agent --region us-central1 --update-env-vars OCR_ENABLED=true
```

**Docker 기본**

```bash
docker --version; docker info             # 설치와 데몬 확인
docker run --rm IMAGE CMD                 # 실행 뒤 컨테이너 삭제
docker run --name NAME IMAGE CMD          # 이름을 붙여 실행(남겨 둔다)
docker run -d --name web-a -p 9000:8000 python:3.13-slim-bookworm python -m http.server 8000
docker ps                                 # 실행 중인 컨테이너와 포트
docker rm note-a                          # 컨테이너 삭제
docker rm -f web-a web-b web-c            # 실행 중이어도 강제 삭제
docker stop <컨테이너 ID>                  # 멈춤(exec가 없으면 약 10초 걸린다)
```

**Dockerfile 준비, 빌드, 이미지 안 확인**

```bash
git switch -c add-dockerfile
cp starter/Dockerfile Dockerfile
cp starter/dockerignore .dockerignore

docker build -t friend-agent:local .
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local

docker run --rm friend-agent:local ls -a /app       # .env가 없어야 한다
docker run --rm friend-agent:local ls -a /app/app   # __pycache__가 없어야 한다
docker run --rm friend-agent:local whoami           # appuser
docker image ls friend-agent:local                  # 크기
git restore README.md                               # 캐시 실험 뒤 되돌리기
```

**배포** (`deploy.yml`의 flags 끝에 `--clear-base-image`를 붙인 뒤)

```bash
git --no-pager diff .github/workflows/deploy.yml
git add Dockerfile .dockerignore .github/workflows/deploy.yml
git commit -m "Dockerfile로 실행 환경 정하기"
git push -u origin add-dockerfile
gh pr create --base staging --title "Dockerfile 추가" --body "..."
gh pr checks --watch && gh pr merge --merge
gh pr create --base main --head staging --title "..." --body "..."
gh pr checks staging --watch && gh pr merge staging --merge   # staging→main PR을 이름으로 지정
```

**과제: 실행 사용자 확인과 재빌드 비교**

```bash
docker run -d --name friend-agent-test -p 8080:8080 --env-file .env friend-agent:local
docker exec friend-agent-test whoami
docker build --no-cache -t friend-agent:try-a .
docker image inspect --format "{{.Id}}" friend-agent:try-a friend-agent:try-b
diff <(docker run --rm --entrypoint pip friend-agent:try-a freeze) <(docker run --rm --entrypoint pip friend-agent:try-b freeze) && echo "패키지 목록 같음"
docker rmi friend-agent:try-a friend-agent:try-b
```

## 7. 한 번 만든 이미지로 배포하기

**Artifact Registry 저장소와 권한**

```bash
gcloud artifacts docker images list us-central1-docker.pkg.dev/<PROJECT_ID>/<저장소>[/<이미지>] --include-tags
gcloud artifacts repositories describe <저장소> --location us-central1

gcloud artifacts repositories create friend-agent --project <PROJECT_ID> --repository-format docker --location us-central1
gcloud artifacts repositories add-iam-policy-binding friend-agent --project <PROJECT_ID> --location us-central1 \
  --member "serviceAccount:github-deployer@<PROJECT_ID>.iam.gserviceaccount.com" --role roles/artifactregistry.writer
gh variable set AR_REPO --body "us-central1-docker.pkg.dev/<PROJECT_ID>/friend-agent"
```

**빌드, push, 다이제스트 확인**

```bash
gcloud auth configure-docker us-central1-docker.pkg.dev --quiet
docker build --tag "$IMAGE" .
docker push "$IMAGE"
docker image inspect --format "{{.Architecture}}" <이미지>

git fetch origin && git log -1 --format=%H origin/main             # 원격 브랜치 최신 커밋

gcloud run revisions list --service friend-agent --region us-central1
gcloud run revisions describe <리비전> --region us-central1 --format "value(status.imageDigest)"
gcloud run services describe friend-agent-staging --region us-central1 --format "value(status.latestReadyRevisionName)"
```

**수동 승격** (다이제스트 주소를 그대로 쓰고 COMMIT_SHA만 바꾼다)

```bash
gcloud run deploy friend-agent --region us-central1 --image <...@sha256:...> --update-env-vars COMMIT_SHA=<커밋 SHA>

# 워크플로 안에서: 트래픽이 가장 큰 리비전과 그 COMMIT_SHA
gcloud run services describe "$STAGING_SERVICE" --region us-central1 --format json | jq -r '.status.traffic | max_by(.percent) | .revisionName'
jq -r '.spec.containers[0].env[] | select(.name=="COMMIT_SHA") | .value' rev.json
```

**정리 정책과 비공개 서비스 호출**

```bash
gcloud artifacts repositories set-cleanup-policies <저장소> --project <PROJECT_ID> --location us-central1 --policy docs/cleanup-policy.json --dry-run
gcloud artifacts repositories set-cleanup-policies <저장소> --project <PROJECT_ID> --location us-central1 --policy docs/cleanup-policy.json --no-dry-run
gcloud logging read '... protoPayload.request.validateOnly=true' --resource-names="projects/<PROJECT_ID>" --project <PROJECT_ID>   # 드라이런 결과(감사 로그)

curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" "$URL/version"
```

**고장 난 Dockerfile 실습 공통**

```bash
cp starter/incidents/dockerfiles/<문제>/Dockerfile Dockerfile
docker run --rm -p 8080:8080 --env-file .env <이미지>
docker run --rm <이미지> ls -a /app     # 포함된 파일 확인
docker run --rm <이미지> whoami         # 실행 사용자 확인
git restore Dockerfile .dockerignore
docker image rm <이미지>
```

## 8. 로드밸런서로 무중단 배포 구성하기

**시작 상태 확인과 컨테이너 구성**

```bash
python -c "import httpx"              # 가상환경에 httpx가 있는지
docker info
docker images friend-agent:local
docker build -t friend-agent:local .  # 이미지가 없으면 빌드

docker network create bg-lab
docker run -d --name blue  --network bg-lab -e LLM_PROVIDER=fake -e K_REVISION=blue  -e BANNER=BLUE  friend-agent:local
docker run -d --name green --network bg-lab -e LLM_PROVIDER=fake -e K_REVISION=green -e BANNER=GREEN friend-agent:local
docker run -d --name bg-nginx --network bg-lab -p 8080:80 -v "$HOME/bluegreen-lab:/etc/nginx/conf.d" nginx:1.27-alpine
docker ps
docker exec bg-nginx cat /etc/nginx/conf.d/default.conf   # Nginx가 읽는 설정 확인
```

**전환 전 확인, 전환과 롤백**

```bash
docker exec bg-nginx wget -qO- http://green:8080/health
docker exec bg-nginx wget -qO- http://green:8080/version

# macOS 기준. Linux는 sed -i 뒤의 '' 를 지운다. Windows는 편집기로 고친다.
sed -i '' 's/server blue:8080;/server green:8080;/' ~/bluegreen-lab/default.conf   # 전환
sed -i '' 's/server green:8080;/server blue:8080;/' ~/bluegreen-lab/default.conf   # 롤백
docker exec bg-nginx nginx -t           # 문법 검사 (test is successful)
docker exec bg-nginx nginx -s reload    # 재시작 없이 적용 (signal process started)
```

**측정과 장애 실험**

```bash
python scripts/watch_requests.py http://localhost:8080                # 기본 5분
python scripts/watch_requests.py http://localhost:8080 --seconds 60

docker stop green
docker start green                       # 다시 띄운 뒤에는 reload가 필요하다
docker logs bg-nginx 2>&1 | grep unreachable
docker logs bg-nginx 2>&1 | grep "timed out"
docker restart blue
```

**DB 연결 후 재기동과 정리**

```bash
docker rm -f blue green
docker run -d --name blue  --network bg-lab --env-file .env -e LLM_PROVIDER=fake -e K_REVISION=blue  -e BANNER=BLUE  friend-agent:local
docker run -d --name green --network bg-lab --env-file .env -e LLM_PROVIDER=fake -e K_REVISION=green -e BANNER=GREEN friend-agent:local
docker exec bg-nginx nginx -s reload
docker logs blue 2>&1 | head -5          # "storage": "supabase", "auth": "supabase" 확인

docker rm -f blue green bg-nginx
docker network rm bg-lab
```

## 9. Cloud Run으로 무중단 배포하기

**시작 상태 확인**

```bash
gcloud config list
gcloud run services list --region us-central1
gh variable list
git branch -r
ls .github/workflows
grep -n -e "docker build" -e "image:" .github/workflows/deploy.yml
```

**Supabase 시크릿 연결** (권한은 시크릿 하나씩 준다. 프로젝트 전체에 주지 않는다)

```bash
gcloud secrets add-iam-policy-binding supabase-secret-staging \
  --member "serviceAccount:friend-agent-runtime@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role roles/secretmanager.secretAccessor
gcloud secrets add-iam-policy-binding supabase-secret-production \
  --member "serviceAccount:friend-agent-runtime@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role roles/secretmanager.secretAccessor

# staging 예시. production은 friend-agent / supabase-secret-production으로 바꾼다
gcloud run services update friend-agent-staging --region us-central1 \
  --update-env-vars STORAGE=supabase,AUTH=supabase,SUPABASE_URL=<URL>,SUPABASE_PUBLISHABLE_KEY=<publishable key> \
  --update-secrets SUPABASE_SECRET_KEY=supabase-secret-staging:latest
```

**배포 중 요청 측정과 스타트업 프로브**

```bash
python scripts/watch_requests.py https://<서비스 주소> --seconds 120   # 첫 번째 터미널, 최대 5분

# 이미지를 다시 빌드하지 않고 새 리비전 만들기 (기본 배포: 준비되면 100%)
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars BANNER=측정1
# 준비가 늦은 버전 흉내
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars SLOW_START_SECONDS=30,BANNER=측정2
# /health 스타트업 프로브 (5초 간격, 12회, 응답 대기 2초)
gcloud run services update friend-agent-staging --region us-central1 \
  --startup-probe=httpGet.path=/health,periodSeconds=5,failureThreshold=12,timeoutSeconds=2 \
  --update-env-vars BANNER=측정3
# 실습용 환경변수 제거
gcloud run services update friend-agent-staging --region us-central1 --remove-env-vars SLOW_START_SECONDS,BANNER
```

**블루그린과 카나리**

```bash
# 지금 트래픽 상태 (latestRevision: true가 있는지로 고정 여부를 판단한다)
gcloud run services describe friend-agent-staging --region us-central1 --format "yaml(status.traffic)"

# 블루그린: 0% 배포 + 태그 → 태그로 100% 전환 → 필요하면 롤백
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars "BANNER=GREEN" --no-traffic --tag green
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=100
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-revisions <이전 리비전>=100

# 카나리: 비율을 단계적으로 올린다
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=10
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=50
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-tags green=100

# 트래픽 고정 해제, 태그 제거
gcloud run services update-traffic friend-agent-staging --region us-central1 --to-latest
gcloud run services update-traffic friend-agent-staging --region us-central1 --remove-tags green
```

- Metrics Explorer에서는 Cloud Run Revision > Request Count를 고르고, `service_name`으로 필터링한 뒤 `revision_name`으로 묶어 본다.

---

# 3부. 코드 파일 모음

## 2번 노드: 첫 배포용 hello 앱

buildpacks가 읽는 파일은 네 개다. 이름이나 위치가 틀리면 라이브러리가 빠지거나 내가 정하지 않은 Python 버전으로 이미지가 만들어진다.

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
```

```text
# my-hello/Procfile
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```

```text
# my-hello/.python-version  (2026년 10월 기준 소스 배포가 지원하는 3.13 이상)
3.13
```

## 3번 노드: 부하 테스트 스크립트

표준 라이브러리만 써서 따로 설치할 것이 없다. 교안에 나온 핵심 구조이고, 결과를 요약해 출력하는 부분은 주석으로만 남아 있다.

```python
"""서비스 URL에 동시 요청을 보내고 응답 코드와 응답 시간을 요약한다.
사용법: python load_test.py <서비스 URL>/slow 50
"""
import sys, time, urllib.error, urllib.request
from concurrent.futures import ThreadPoolExecutor

url = sys.argv[1]
total = int(sys.argv[2]) if len(sys.argv) > 2 else 50

def send(_):
    start = time.time()
    try:
        with urllib.request.urlopen(url, timeout=120) as response:
            code = str(response.status)
    except urllib.error.HTTPError as error:
        code = str(error.code)
    except Exception:
        code = "연결 실패"
    return code, time.time() - start

with ThreadPoolExecutor(max_workers=total) as pool:
    results = list(pool.map(send, range(total)))
# 이후 응답 코드별 개수, p50 / p95 / 최대 응답 시간을 출력
```

## 4번 노드: 첫 워크플로 hello.yml

러너가 비어 있는 컴퓨터라는 것과, 로컬에만 있는 `.env`가 러너에는 없다는 것을 눈으로 확인하는 워크플로다.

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

## 4번 노드: 배포 워크플로 deploy.yml

main에 머지되면 Cloud Run에 소스 배포한다. 액션 버전은 템플릿에 적힌 그대로 두는 것이 작업 규칙이었다.

```yaml
# .github/workflows/deploy.yml
# main 브랜치에 머지되면 Cloud Run에 소스 배포한다.
# 사용법: 이 파일을 .github/workflows/deploy.yml 로 복사하고, 저장소 Settings > Secrets and variables > Actions > Variables 에
#   GCP_PROJECT_ID, WIF_PROVIDER, DEPLOY_SA, RUNTIME_SA, BUILD_SA 를 넣는다(값은 docs/wif-setup.md 절차의 결과).
# 이 파일의 액션 버전은 바꾸지 않는다.
name: deploy

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write   # GitHub이 Google Cloud에 "이 저장소의 이 워크플로"임을 증명하는 토큰을 받는 권한

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.DEPLOY_SA }}

      - id: deploy
        uses: google-github-actions/deploy-cloudrun@v3
        with:
          service: friend-agent
          region: us-central1
          project_id: ${{ vars.GCP_PROJECT_ID }}
          source: .
          env_vars: |
            COMMIT_SHA=${{ github.sha }}
          flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }}

      - name: 배포 주소
        run: echo "배포된 주소 ${{ steps.deploy.outputs.url }}"
```

## 5번 노드: 테스트 코드

템플릿에 있던 테스트 예시와, `docs/examples.md`의 예시 E07을 옮겨 직접 추가한 테스트다.

```python
# tests/test_app.py 의 테스트 예시
def test_crisis_message_gets_fixed_safety_reply():
    events = chat("요즘 너무 죽고 싶어")
    text = "".join(e["text"] for e in events if e["type"] == "delta")
    assert "109" in text
```

```python
# tests/test_reminder_time.py
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)

def test_reminder_is_saved_in_korean_time():
    # 예시 E07: "내일 아침 8시에 물 마시라고 알려 줘" → 약속 시각은 한국 시간 08:00
    client.post("/api/chat", json={"message": "내일 아침 8시에 물 마시라고 알려 줘"})
    labels = [r["due_label"] for r in client.get("/api/reminders").json() if r["text"] == "물 마시기"]
    assert labels and labels[-1].endswith("08:00")
```

5번 노드의 환경별 배포 워크플로(`starter/workflows/deploy-envs.yml`)는 교안에 전문이 없어서 구조만 적어 둔다.

- staging이나 main 브랜치에 커밋이 들어오면 먼저 `ci.yml`의 테스트를 재사용 워크플로(`workflow_call`)로 불러 돌린다.
- `needs: test`가 있어서 테스트가 통과해야 배포 작업이 시작된다.
- 브랜치가 main이면 production 환경, 아니면 staging 환경으로 실행되고, 서비스 이름과 ENV는 그 환경의 변수에서 읽는다.

## 6번 노드: Dockerfile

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

`.dockerignore`에는 `.env`, `.venv`, `.git`, `tests`, `docs`처럼 이미지에 필요 없는 파일을 적는다. 하위 폴더의 캐시까지 빼려면 `**/__pycache__/`처럼 `**/`를 붙인다.

## 7번 노드: 승격 워크플로와 정리 정책

staging 브랜치에서만 이미지를 만들고, main에서는 staging 리비전의 이미지를 다이제스트로 찾아 그대로 배포한다. 아래는 `deploy.yml`의 deploy 작업에서 바뀐 부분만 옮긴 것이다.

```yaml
# 승격 워크플로: .github/workflows/deploy.yml 의 deploy 작업 (바뀐 부분)
    env:
      STAGING_SERVICE: friend-agent-staging
    steps:
      # (checkout, auth, setup-gcloud 단계는 그대로)

      # 1. staging 브랜치에서만 이미지를 만들고, 이미지 이름과 커밋을 다음 단계로 넘긴다
      - name: 이미지 만들기와 올리기 (staging)
        if: github.ref_name != 'main'
        run: |
          IMAGE="${{ vars.AR_REPO }}/friend-agent:${{ github.sha }}"
          gcloud auth configure-docker us-central1-docker.pkg.dev --quiet
          docker build --tag "$IMAGE" .
          docker push "$IMAGE"
          echo "IMAGE=$IMAGE" >> "$GITHUB_ENV"
          echo "COMMIT=${{ github.sha }}" >> "$GITHUB_ENV"

      # 2. main 브랜치에서는 이미지를 만들지 않고, staging 리비전의 다이제스트와 커밋을 찾는다
      - name: staging 이미지 찾기 (production 승격)
        if: github.ref_name == 'main'
        run: |
          # 트래픽 비율이 가장 큰 항목의 리비전 이름을 꺼낸다
          REV=$(gcloud run services describe "$STAGING_SERVICE" --region us-central1 --format json | jq -r '.status.traffic | max_by(.percent) | .revisionName')
          gcloud run revisions describe "$REV" --region us-central1 --format json > rev.json
          echo "IMAGE=$(jq -r '.status.imageDigest' rev.json)" >> "$GITHUB_ENV"
          # 환경변수 목록에서 이름이 COMMIT_SHA 인 값을 꺼낸다
          echo "COMMIT=$(jq -r '.spec.containers[0].env[] | select(.name=="COMMIT_SHA") | .value' rev.json)" >> "$GITHUB_ENV"
          echo "staging 리비전 $REV 의 이미지를 승격한다"

      # 3. 배포 단계는 넘겨받은 이미지와 커밋을 쓴다 (다른 줄은 그대로)
      - id: deploy
        uses: google-github-actions/deploy-cloudrun@v3
        with:
          ...
          image: ${{ env.IMAGE }}
          env_vars: |
            COMMIT_SHA=${{ env.COMMIT }}
            ENV=${{ vars.ENV }}
```

`docs/cleanup-policy.json`은 7일이 지난 이미지를 지우되, 최근 10개는 남기는 정책이다.

```json
[
  {"name": "delete-older-than-7d", "action": {"type": "Delete"}, "condition": {"tagState": "any", "olderThan": "7d"}},
  {"name": "keep-most-recent-10", "action": {"type": "Keep"}, "mostRecentVersions": {"keepCount": 10}}
]
```

## 8번 노드: Nginx 설정

먼저 설정 파일을 읽는 연습에 쓴 예시다. `weight`, `backup`, `proxy_connect_timeout`이 한 파일에 다 들어 있다.

```nginx
upstream my_app {
    zone my_app 64k;
    server 10.0.0.1:8080 weight=3;
    server 10.0.0.2:8080;
    server 10.0.0.3:8080 backup;
}

server {
    listen 80;
    location / {
        proxy_pass http://my_app;
        proxy_connect_timeout 2s;
    }
}
```

실습에서 쓴 `~/bluegreen-lab/default.conf`다. 주석을 풀고 바꾸는 줄에 따라 블루그린, 카나리, 빠른 장애 전환이 된다.

```nginx
# 블루그린 (한 줄) / 카나리 (가중치) / 빠른 장애 전환
upstream active_app {
    zone active_app 64k;
    server blue:8080;                 # 블루그린: 이 한 줄을 green:8080 으로 교체
    # server blue:8080 weight=3;      # 카나리/분산: 3:1
    # server green:8080;
}
server {
    listen 80;
    location / {
        proxy_pass http://active_app;
        # proxy_connect_timeout 1s;   # 장애 서버를 1초 만에 포기하고 다른 서버로
    }
}
```

## 노드별로 달라진 deploy.yml의 flags 줄

같은 `flags:` 줄을 노드마다 고쳤다. 어느 노드에서 무엇이 붙었는지 한곳에 모아 둔다.

```yaml
# 4번 노드: 실행용·빌드용 서비스 계정 지정
flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }}

# 6번 노드: buildpacks 자동 베이스 이미지 업데이트 기록 지우기 (Dockerfile 배포로 바꿀 때)
flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }} --clear-base-image

# 7번 노드: 러너에서 이미지를 빌드하므로 --build-service-account와 --clear-base-image를 뺀다
flags: --service-account=${{ vars.RUNTIME_SA }}

# 9번 노드: /health 스타트업 프로브를 붙인다
flags: --service-account=${{ vars.RUNTIME_SA }} --startup-probe=httpGet.path=/health,periodSeconds=5,failureThreshold=12,timeoutSeconds=2
```

9번 노드에서는 직접 해 보기 과제로 배포 단계를 "0% 배포 + 태그 → 태그 URL로 스모크 테스트(/health, /version의 커밋 확인, 재시도, 실패하면 중단) → 이전 리비전 이름을 로그에 남기고 100% 전환"으로 나누고, `rollback.yml`(workflow_dispatch로 실행, 리비전 이름을 입력받거나 자동으로 찾음, 같은 WIF 인증)을 새로 만든다. 교안에 정답이 없는 과제라 여기에는 코드를 넣지 않았다.

---

# 4부. 실행하기 전에 한 번 더 볼 명령

2번 노드에서 배운 기준은 "이 명령이 **무엇을 만들고, 바꾸고, 지우고, 공개하는가**"를 먼저 읽는 것이었다. 템플릿의 `CLAUDE.md`와 `.claude/settings.json`이 이 기준을 담고 있고, 직접 명령을 칠 때도 같은 기준으로 거른다.

| 묶음 | 명령 | 확인할 것 |
|---|---|---|
| **실행하지 않음** | 서비스 계정 키 파일 만들기 `iam service-accounts keys create` | 파일이 유출되면 누구나 그 계정으로 행동할 수 있다 |
| | Owner·Editor 역할 주기 `--role=roles/editor` | 오류와 상관없는 권한까지 함께 준다 |
| | 프로젝트 삭제 `projects delete` | 모든 서비스와 데이터가 함께 사라진다 |
| **확인 후 판단** | 공개 설정 `--allow-unauthenticated` | 인증 없는 호출을 허용한다. 요청마다 LLM API 비용이 드는 서비스인가? |
| | 삭제 `run services delete`, `artifacts packages delete` | 지우는 대상의 이름과 리전이 맞는가? |
| | 권한 주기 `add-iam-policy-binding` | 역할 이름이 좁은가? 대상이 프로젝트 전체인가, 하나인가? |
| **실행** | 조회 `gcloud config list`, `describe`, `list` | 아무것도 바꾸지 않는다 |
| | 정해 둔 대로 배포 `run deploy hello --source .` | 정해 둔 서비스 이름, 리전과 같은가? |
| | 설정 하나 바꾸기 `--max-instances=2` | 바꾸려던 설정 하나만 바꾸는가? |

모듈 뒤쪽 노드에서 나온 명령 중에서도 되돌리기 어려운 것이 있다. 아래 명령은 친 다음에 무엇이 사라지는지 알고 실행한다.

- `git reset --hard origin/main`: 커밋하지 않은 변경과 로컬 커밋이 사라진다. 5번 노드에서는 브랜치 보호에 막힌 커밋을 지울 때만 썼다.
- `docker rm -f`: 실행 중인 컨테이너도 바로 지운다.
- `gcloud artifacts repositories set-cleanup-policies ... --no-dry-run`: 정리 정책이 실제로 이미지를 지우기 시작한다. 먼저 `--dry-run`으로 결과를 확인한다.
- `gcloud secrets remove-iam-policy-binding`: 권한을 회수하기 전에 그 시크릿을 읽는 서비스가 다른 계정으로 옮겨 갔는지 확인한다.

{% endraw %}

---

정리하면서 보니 명령 대부분이 `gcloud run services update`와 `update-traffic` 두 가지에 플래그만 바꿔 붙인 것이었다. 리비전, 트래픽, 환경변수, 시크릿이 각각 어떤 플래그로 바뀌는지 알고 나면 나머지는 이 글에서 찾아 쓰면 된다. 노드마다 왜 이 명령을 썼는지는 [모듈 총정리]({{ site.baseurl }}{% post_url 2026-12-10-production-summary %})에서 노드별 글로 따라가면 된다.
