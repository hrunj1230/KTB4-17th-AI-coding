# 별이삼샵 AI 서버

> 별이삼샵 서비스의 AI 기능(페르소나, 연습대화, 시뮬레이션, 프로필 신뢰 검사 등)을 맡는 FastAPI 서버입니다.

## 목차

- [소개](#소개)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [시작하기](#시작하기)
- [개발](#개발)
- [프로젝트 구조](#프로젝트-구조)
- [브랜치 전략](#브랜치-전략)

## 소개

서비스 백엔드가 호출하는 AI 기능 서버입니다. 모든 API 경로는 `/ai/api` 아래에 있습니다.

이 저장소는 기존 AI 서버의 구조를 분석한 결과를 바탕으로 서버를 처음부터 다시 설계하고 구현합니다.

- **바꾸는 것**: 코드가 놓이는 자리와 의존 방향. 여러 기능이 공유하는 개념은 `domain/`으로, LLM·작업 실행기 같은 기반 서비스는 `infra/`로 올립니다. 버전 차이는 폴더를 복제하지 않고 갈아끼우는 부품으로 표현합니다.
- **유지하는 것**: API 경로, 응답 형식, 환경 변수 이름. v1 경로를 만들지, 응답 형식을 바꿔도 되는지는 아직 정하지 않았습니다 ([docs/CODE_GUIDE.md 15절](docs/CODE_GUIDE.md#15-정해지지-않은-것)).

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 온보딩 · 페르소나 생성 | 온보딩 대화로 사용자 성향을 파악하고 페르소나를 만듭니다. |
| 말투 추출 | 업로드한 카카오톡 대화에서 말투를 분석해 페르소나에 반영합니다. |
| 연습대화 | 상대 페르소나와 대화를 연습합니다. 응답은 스트리밍으로 받을 수 있습니다. |
| 사용자 메모리 | 대화에서 사용자에 대한 사실을 모아 두고, 다음 대화에서 비슷한 사실을 찾아 씁니다 (pgvector). |
| 채팅 종료 | 대화를 끝낼 때 보낼 메시지의 초안을 만들고 확정합니다. |
| 시뮬레이션 | 두 페르소나의 대화 대본을 만들고 검증한 뒤 리포트를 씁니다. |
| 프로필 신뢰 | 대표사진 품질·정면 검사, AI 생성 사진 검사, 라이브 촬영 얼굴 인증을 합니다. |
| 카드 | 피드백 카드와 문장 판정 카드를 내주고 사용자 답변을 모읍니다. |

## 기술 스택

| 분야 | 사용 기술 |
| --- | --- |
| 언어 · 패키지 관리 | Python 3.12, uv |
| 웹 프레임워크 | FastAPI, Uvicorn, Pydantic, pydantic-settings |
| 데이터베이스 | PostgreSQL, pgvector, SQLAlchemy (asyncio), asyncpg, Alembic |
| LLM · 에이전트 | OpenAI 호환 API (OpenRouter, vLLM 등), LangGraph, tokenizers |
| 이미지 · 얼굴 처리 | OpenCV, MediaPipe, ONNX Runtime, Pillow, c2pa-python |
| 모니터링 | Langfuse, Sentry, Prometheus (prometheus-fastapi-instrumentator) |
| 테스트 · 린트 | pytest, Ruff |

## 시작하기

### 요구 사항

- Python 3.12 이상
- [uv](https://docs.astral.sh/uv/)
- PostgreSQL (pgvector 확장 포함)

### 설치

```bash
git clone <저장소 주소>
cd final_project
uv sync
```

### 환경 변수

`.env.example`을 복사해 `.env`를 만들고 값을 채웁니다.

```bash
cp .env.example .env
```

| 구분 | 주요 변수 | 설명 |
| --- | --- | --- |
| LLM | `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | 메인 LLM (OpenAI 호환 API) |
| SLM (선택) | `SLM_*`, `PRACTICE_SLM_*` | 태깅·추출, 연습대화용 별도 서버. 비우면 메인 LLM 사용 |
| DB · 서버 | `DATABASE_URL`, `INTERNAL_API_KEY` | DB 접속 주소, 내부 API 키 |
| 모니터링 | `LANGFUSE_*`, `SENTRY_*` | 비워 두면 전송하지 않음 |
| 프로필 신뢰 | `*_MODEL_PATH`, `LIVENESS_*`, 각종 임계값 | 대표사진 심사·얼굴 인증 설정 |

전체 목록과 기본값은 [.env.example](.env.example)의 주석을 참고하세요.

### 모델 파일

얼굴 검출·인식 등에 쓰는 모델 파일을 `models/` 아래에 둡니다. 파일 이름은 `.env.example`의 `*_MODEL_PATH` 값을 따릅니다.

TODO: 모델 파일을 받는 방법을 적어 주세요.

### 실행

TODO: 앱 진입점이 정해지면 DB 마이그레이션·서버 실행 명령을 적어 주세요.

## 개발

```bash
# 테스트
uv run pytest

# 린트
uv run ruff check .

# 포맷
uv run ruff format .
```

## 프로젝트 구조

목표 구조입니다. 아직 작성 중이라 모든 폴더가 있지는 않습니다.

```text
app/
├── main.py        # 조립: 라우터 · lifespan · 예외 핸들러
├── core/          # 기능 이름을 모르는 공통 (설정 · DB · 오류 · 보안 · 관측)
├── data/          # 테이블 정의와 SQL 전부 (models · repositories · uow)
├── infra/         # 여러 기능이 쓰는 기반 서비스 (llm · jobs · guardrail · embedding · vision)
├── domain/        # 공유 개념, DB · HTTP · LLM 모름 (persona · matching · text)
└── features/      # 기능별 라우트 · 서비스 · 프롬프트
docs/
└── CODE_GUIDE.md  # 코드 규칙 · 만드는 순서
```

의존 방향은 `features → data · domain · infra · core`, `data → domain · core`, `infra → core`입니다. 기능끼리는 서로 import하지 않고, 다른 기능의 데이터는 `data`를 거쳐 읽고 씁니다. 자세한 규칙은 [docs/CODE_GUIDE.md](docs/CODE_GUIDE.md)를 보세요.

## 브랜치 전략

- `main`: 배포 브랜치
- `dev`: 개발 통합 브랜치

TODO: 브랜치 이름 규칙, 커밋 메시지 규칙, PR 절차를 적어 주세요.
