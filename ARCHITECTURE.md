# TrueBuy Architecture & Dependencies (macOS Python 3.12 / BigQuery / Cloud Run)

## 1. 폴더 구조 (단일 책임 모듈화)
TrueBuy/
├── PRD.md
├── ARCHITECTURE.md
├── RULES.md
├── .env.example
├── .gitignore
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI 앱 초기화, CORS, 전역 예외 핸들러, 라우터 등록
│   │   ├── config.py            # .env 환경 변수 로드 및 필수 키 검증
│   │   ├── exceptions.py        # 커스텀 예외 클래스 정의
│   │   ├── schemas.py           # Pydantic v2 입출력 스키마
│   │   ├── db/
│   │   │   ├── bq_client.py     # BigQuery 클라이언트 초기화 및 테이블 자동 생성(DDL)
│   │   │   └── repository.py    # BigQuery 파라미터화 쿼리 조회 및 JSON 적재(Append-Only)
│   │   ├── services/
│   │   │   ├── naver_api.py     # 네이버 검색 Open API 비동기 클라이언트 (Semaphore 포함)
│   │   │   └── grounding.py     # Gemini Search Grounding 수집 함수
│   │   ├── agents/
│   │   │   ├── base.py          # google-genai 클라이언트 초기화 및 공통 로깅/재시도 래퍼
│   │   │   ├── ad_skeptic.py    # Flash 광고 판별 에이전트
│   │   │   ├── flaw_verdict.py  # Pro 단점 추출 및 판정 에이전트
│   │   │   ├── verifier.py      # 코드 URL 대조 + Pro 팩트체크 에이전트
│   │   │   └── orchestrator.py  # 전체 파이프라인 및 SSE 이벤트 제너레이터
│   │   └── routers/
│   │       ├── analysis.py      # POST /api/analyze/stream (SSE), GET /api/products
│   │       ├── compare.py       # GET /api/compare?p1=...&p2=...
│   │       └── metrics.py       # GET /api/metrics
│   ├── scripts/
│   │   ├── seed_products.json   # 사전 배치 대상 10~12개 모델 리스트
│   │   └── batch_ingest.py      # orchestrator를 호출하는 사전 적재 스크립트
│   ├── requirements.txt
│   ├── .dockerignore            # .env, .venv, __pycache__, *.json 인증파일 제외
│   └── Dockerfile               # FROM python:3.12-slim
└── frontend/
    ├── src/
    │   ├── api/client.ts        # 백엔드 REST 및 SSE 통신 모듈
    │   ├── components/          # UI 컴포넌트
    │   └── pages/               # MainPage, ComparePage, MetricsPage
    └── package.json

## 2. 의존성 버전 정책 (macOS multi_agent_lib 기준)
- `opentelemetry` 관련 패키지는 임의 고정 금지 (의존성 충돌 방지).
- 구버전 `google-generativeai` 설치 금지.

### Backend (`backend/requirements.txt`, Python 3.12)
fastapi>=0.115,<1
uvicorn>=0.30,<1
pydantic>=2.9,<3
python-dotenv>=1.0,<2
google-genai>=2.34,<3
google-cloud-bigquery>=3.26,<4
google-auth>=2,<3
httpx[socks]>=0.27,<1

### Frontend (`frontend/package.json`, Node 24 LTS)
- react: ^18.3.1
- vite: ^6.0.0
- tailwindcss: ^3.4.0 (v4 문법 충돌 방지 위해 v3 고정)
- recharts: ^2.13.0
- lucide-react: ^0.460.0

## 3. BigQuery 테이블 명세 (Location: asia-northeast3)
데이터셋: `${BQ_DATASET}` (환경 변수로 주입)

1. `products` (Append-Only):
   - `analysis_id` (STRING), `product_name` (STRING), `category` (STRING), `status` (STRING), `verdict` (STRING), `ad_suspicion_score` (INT64), `report_json` (JSON 또는 STRING), `created_at` (TIMESTAMP)
2. `review_evidences`:
   - `analysis_id` (STRING), `product_name` (STRING), `source` (STRING), `url` (STRING), `snippet` (STRING), `is_ad` (BOOL), `ad_reason` (STRING), `created_at` (TIMESTAMP)
3. `agent_logs`:
   - `analysis_id` (STRING), `product_name` (STRING), `agent_name` (STRING), `model_version` (STRING), `latency_ms` (INT64), `token_count` (INT64), `retry_count` (INT64), `json_valid` (BOOL), `error_message` (STRING), `created_at` (TIMESTAMP)

## 4. 환경 변수 (`.env.example`)
GCP_PROJECT_ID=YOUR_PROJECT_ID
BQ_DATASET=truebuy_dataset
BQ_LOCATION=asia-northeast3
GEMINI_API_KEY=YOUR_ACTUAL_API_KEY
GEMINI_FLASH_MODEL=gemini-2.5-flash
GEMINI_PRO_MODEL=gemini-2.5-pro
NAVER_CLIENT_ID=YOUR_NAVER_CLIENT_ID
NAVER_CLIENT_SECRET=YOUR_NAVER_CLIENT_SECRET
ALLOWED_ORIGINS=http://localhost:5173