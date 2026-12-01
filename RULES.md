# TrueBuy Vibe Coding Rules (Apple Silicon macOS / Docker / Cloud Run)

## 1. SDK 및 비동기 코드 작성 원칙
- **Gemini SDK:** 반드시 `from google import genai`만 사용한다.
- **Structured Output:** 모든 에이전트 호출은 Pydantic 모델을 `response_schema`로 전달해 JSON 출력을 강제한다.
- **비동기 처리:** `async def` 내부에서 `time.sleep`이나 `requests`를 쓰지 않는다. `asyncio.sleep`과 `httpx.AsyncClient`를 사용한다.
- **BigQuery 블로킹 방지:** `google-cloud-bigquery` Python 클라이언트는 동기(Sync) 방식이므로, FastAPI `async def` 안에서 호출할 때는 `await asyncio.to_thread(...)`로 감싸 이벤트 루프가 멈추지 않게 한다.
- **SQL 인젝션 방지:** BigQuery 조회 시 f-string으로 사용자 입력을 쿼리에 직접 넣지 않고, 반드시 `bigquery.QueryJobConfig(query_parameters=[...])` 파라미터화 쿼리를 사용한다.

## 2. 에러 다발 지점 예외 처리 및 디버깅 규칙
모든 예외는 조용히 넘기지 않고 `logging`으로 `[모듈명] [에러유형] [상세내용]`을 남긴다.

1. **네이버 API (429 Rate Limit / Timeout)**
   - `asyncio.Semaphore(5)`와 `httpx.Timeout(10.0)` 적용.
   - 429 발생 시 1초 대기 후 최대 2회 재시도. 최종 실패 시 빈 리스트(`[]`)를 반환해 Grounding 데이터만으로 파이프라인을 계속 진행한다.
2. **Gemini API 및 JSON 파싱 실패**
   - `agents/base.py`에서 `ValidationError`, `JSONDecodeError`를 잡아 `agent_logs`에 `json_valid=False`로 기록하고 최대 1회 재호출한다.
   - 2회 연속 실패 시 `AgentExecutionError`를 발생시켜 SSE 에러 이벤트로 프론트에 전달한다.
3. **URL 대조 검증 (`verifier.py`)**
   - LLM이 출력한 `evidence_urls`에 `clean_reviews`에 없는 URL이 섞여 있으면 코드로 1차 적발해 `invalid_urls`에 담는다.
4. **SSE 스트리밍 예외 처리**
   - SSE 제너레이터 전체를 `try ... except Exception as e:`로 감싸고, 예외 시 `event: error\ndata: {"code": "...", "message": "..."}\n\n`을 전송한 뒤 안전하게 종료한다.
5. **BigQuery 적재 실패**
   - BigQuery 적재 중 에러가 나도 이미 완성된 분석 리포트 JSON은 사용자 화면에 정상 반환하고, 서버 로그에만 BigQuery 에러를 기록한다.

## 3. Docker 및 Cloud Run 배포 규칙 (Apple Silicon M 시리즈 기준)
- **Dockerfile:** `FROM python:3.12-slim`을 사용하고, Cloud Run 포트 규격에 맞춰 `CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]`으로 실행한다.
- **로컬 테스트 빌드 (네이티브 arm64):** 로컬 맥북에서 빠르게 동작을 확인할 때는 플랫폼 옵션 없이 빌드한다.
  `docker build -t truebuy-backend:local ./backend`
- **Cloud Run 배포 (권장 — Cloud Build 활용):** 로컬 에뮬레이션 지연과 아키텍처 충돌을 피하기 위해, GCP 서버(`linux/amd64`)에서 직접 빌드·배포하는 명령을 사용한다.
  `gcloud run deploy truebuy-backend --source ./backend --region asia-northeast3 --allow-unauthenticated`
- **로컬에서 직접 amd64 이미지를 만들어 푸시해야 할 경우에만 사용:**
  `docker buildx build --platform linux/amd64 -t [ARTIFACT_REGISTRY_URL]/truebuy-backend:v1 --push ./backend`
- **인증 보안:** `.dockerignore`와 `.gitignore`에 `.env`와 로컬 인증 파일(`*.json`)을 추가한다. Cloud Run에서는 IAM 서비스 계정 권한으로 BigQuery에 접근하므로 로컬 ADC 파일을 이미지에 복사하지 않는다.
- **단독 CLI 테스트:** 프론트엔드 연동 전 `python -m app.agents.orchestrator "소니 WH-1000XM5"`로 터미널에서 5단계 파이프라인과 BigQuery 적재를 단독 검증할 수 있게 작성한다.