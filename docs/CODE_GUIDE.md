# 코드 가이드 (초안)

이 저장소에서 코드를 짤 때 지키는 규칙입니다. 기준은 기존 AI 서버 구조 설명서의 "목표 구조"이고, 여기에 `data/` 계층을 더했습니다 ([15절](#15-정해지지-않은-것) 6번).

Cursor Tab은 이 문서를 읽지 않습니다. Tab은 최근 편집, 주변 코드, 린터 오류를 보고 제안합니다. 그래서 규칙을 세 곳에 둡니다.

- **이 문서**: 코드를 짜는 사람이 봅니다.
- **코드**: 기준이 되는 기능 하나, 파일 독스트링, 타입. Tab은 이것을 따라 합니다.
- **도구**: Ruff, import-linter. 어기면 오류가 납니다. ([12절](#12-도구로-거는-규칙))

정해지지 않은 질문은 [15절](#15-정해지지-않은-것)에 모았습니다.

## 목차

1. [바꾸지 않는 것](#1-바꾸지-않는-것)
2. [폴더 구조](#2-폴더-구조)
3. [의존 방향](#3-의존-방향)
4. [기능 폴더 안의 파일](#4-기능-폴더-안의-파일)
5. [LLM 호출](#5-llm-호출)
6. [DB와 트랜잭션](#6-db와-트랜잭션)
7. [백그라운드 작업](#7-백그라운드-작업)
8. [오류와 인증](#8-오류와-인증)
9. [설정](#9-설정)
10. [버전 차이는 부품으로](#10-버전-차이는-부품으로)
11. [프로세스 메모리 상태](#11-프로세스-메모리-상태)
12. [도구로 거는 규칙](#12-도구로-거는-규칙)
13. [Cursor Tab으로 짤 때](#13-cursor-tab으로-짤-때)
14. [만드는 순서](#14-만드는-순서)
15. [정해지지 않은 것](#15-정해지지-않은-것)

## 1. 바꾸지 않는 것

| 항목 | 이유 |
| --- | --- |
| API 경로 (`/ai/api/v1/...`, `/ai/api/v2/...`) | 백엔드가 이미 이 경로를 부릅니다. |
| 응답 JSON 필드, 오류 `detail` 형식 | 백엔드가 읽고 있을 수 있습니다. 바꿔도 되는지는 아직 모릅니다 ([15절](#15-정해지지-않은-것) 4번). 그때까지는 그대로 둡니다. |
| 환경 변수 이름 | 운영 `.env`와 Jenkins 설정을 그대로 쓰기 위해서입니다. |

바꾸는 것은 코드가 놓이는 자리와 의존 방향입니다.

경로와 응답 형식을 지키는지는 OpenAPI 비교 테스트로 확인합니다 ([14절](#14-만드는-순서) 1번).

## 2. 폴더 구조

```text
app/
├─ main.py            조립: 라우터·lifespan·예외 핸들러
├─ core/              기능 이름을 모르는 공통
│  ├─ config/         묶음별 Settings
│  ├─ db.py           Base·엔진·세션
│  ├─ errors.py       DomainError + 전역 핸들러
│  └─ security.py · observability.py · http_metrics.py
├─ data/              테이블과 SQL 전부
│  ├─ models/         테이블 정의 (주제별 파일)
│  ├─ repositories/   조회·저장 함수
│  └─ uow.py          작업 단위: 트랜잭션 + 저장소 묶음
├─ infra/             여러 기능이 쓰는 기반 서비스
│  ├─ llm/            클라이언트 1개·과업 정책·SLM·JSON
│  ├─ jobs/           잡 실행기·스위퍼 (상태 전이는 data)
│  ├─ guardrail/      규칙·모드 (기록은 data)
│  ├─ embedding/      KURE-v1 임베더
│  └─ vision/         얼굴 분석기·모델 로더
├─ domain/            공유 개념 (DB·HTTP·LLM 모름)
│  ├─ persona/        차원·모델·describe·점수
│  ├─ matching/       궁합 규칙·점수 조립·서술 규칙
│  └─ text.py         sanitize·fact_keys·조사
└─ features/          기능 = 라우트·서비스·프롬프트
   ├─ onboarding/  style_extraction/  practice/
   ├─ memory/  chat_end/  simulation/
   └─ profile_trust/  cards/
```

어디에 둘지 헷갈리면 이렇게 고릅니다.

- 테이블 정의나 SQL이면 어느 기능 것이든 `data/`에 둡니다.
- 그 밖에 기능 이름이 들어가면 `features/`에 둡니다.
- 여러 기능이 같은 개념(페르소나 점수, 궁합 규칙)을 쓰면 `domain/`에 둡니다.
- 여러 기능이 같은 기반 서비스(LLM, 잡, 임베딩)를 쓰면 `infra/`에 둡니다.
- 어떤 기능과도 상관없는 공통(설정, DB 세션, 오류 기본형)이면 `core/`에 둡니다.

## 3. 의존 방향

| 계층 | import해도 되는 것 |
| --- | --- |
| `features` | `data`, `domain`, `infra`, `core` |
| `data` | `domain`, `core` |
| `infra` | `core` |
| `domain` | 없음 (pydantic만) |
| `core` | 없음 (외부 라이브러리만) |

1. `data`는 테이블과 SQL을 맡습니다. 기능이 다른 기능의 데이터가 필요하면 `data`의 저장소 함수를 부릅니다.
2. `infra`는 `data`를 모릅니다. DB 일이 필요하면 `main.py`에서 함수를 넘겨받습니다 ([7절](#7-백그라운드-작업)).
3. `domain`은 pydantic 외에 아무것도 모릅니다. DB, HTTP, LLM을 import하지 않습니다.
4. `core`는 기능 이름을 모릅니다. 기능 이름(`chat_end_message` 같은 것)이나 기능 전용 문구를 넣지 않습니다.
5. **기능끼리 import하지 않습니다.** 두 기능이 같은 개념을 쓰면 `domain`으로, 같은 기반 서비스를 쓰면 `infra`로 올립니다.
6. `_`로 시작하는 이름은 그 모듈 밖에서 import하지 않습니다.
7. **같은 테이블에 쓰는 함수는 `data/repositories`에 한 벌만 둡니다.** 기능 코드에서 INSERT·UPDATE를 직접 짜지 않습니다.

`main.py`는 조립하는 곳이라 모든 계층을 import해도 됩니다.

## 4. 기능 폴더 안의 파일

| 파일 | 맡는 일 | 하지 않는 일 |
| --- | --- | --- |
| `api.py` | 입력 검증, 서비스 호출, 응답 모델과 상태코드 | 저장소 직접 호출, 실행 흐름 조립, 커밋, try/except로 예외를 상태코드로 바꾸기 |
| `service.py` | 규칙과 흐름, 커밋 경계(uow), `DomainError` 던지기 | SQL 직접 작성, `HTTPException` |
| `prompts.py` | 프롬프트 문자열과 조립 함수 | LLM 클라이언트 생성, 재시도 |
| `schemas.py` | 이 기능의 API 입출력 모델 | 여러 기능이 쓰는 개념 (`domain`으로) |

기능 폴더에는 `models.py`와 `repository.py`가 없습니다. 테이블 정의와 SQL은 `data/`에 둡니다 ([6절](#6-db와-트랜잭션)).

버전마다 달라지는 부분은 `engines.py`, `context.py` 같은 부품 파일로 뺍니다 ([10절](#10-버전-차이는-부품으로)).

서비스는 요청마다 `Depends`로 만듭니다. 테스트에서는 `dependency_overrides`로 바꿔 끼웁니다.

## 5. LLM 호출

모든 LLM 호출은 `infra/llm` 한 곳을 지나갑니다. 기능 코드는 과업 이름과 프롬프트만 넘기고 결과를 받습니다.

```python
# 기능 코드
data = await llm.complete_json("chat-end-drafts", system=sys, messages=msgs)
```

```python
# infra/llm/policies.py — 과업 이름 → 정책
POLICIES = {
    "persona-tagging": Policy(model="main_v1", slm="tagging", timeout_s=15, max_tokens=120),
    "chat-end-drafts": Policy(model="main_v1", timeout_s=10, max_tokens=700, retries=1),
    "v2-memory-extract": Policy(model="main_v2", timeout_s=25, max_tokens=1500),
}
```

규칙은 다음과 같습니다.

- LLM 클라이언트는 `infra/llm`에서만 만듭니다. `AsyncOpenAI(max_retries=0)`으로 SDK 기본 재시도를 끄고, 재시도는 우리 규칙 하나로 합니다.
- 재시도하는 오류는 타임아웃, 연결 오류, 429, 5xx, 빈 응답뿐입니다. 타임아웃은 시도마다 새로 잡습니다.
- 모델, 타임아웃, `max_tokens`, SLM 대상 여부는 정책 표 한 곳에 둡니다.
- 정책 표에 없는 과업 이름이 들어오면 바로 오류를 냅니다. 조용히 메인 LLM으로 보내지 않습니다.
- LLM 오류 클래스는 `infra/llm`에 한 계층만 둡니다. 기능마다 `LLMError`를 새로 만들지 않습니다.
- Langfuse 기록은 통로가 합니다. 기능은 메타데이터만 넘깁니다.
- SLM에서 메인 LLM으로 넘어가는 폴백은 통로가 합니다. 사용자에게 보여 줄 고정 문장 폴백은 기능이 합니다.

v1·v2 과업은 정책 표의 행으로 나눕니다. 그러면 v1 설정을 고쳐도 v2 과업은 바뀌지 않습니다. 그래서 호출 코드를 버전별로 복제할 필요가 없습니다.

## 6. DB와 트랜잭션

### data 계층

| 위치 | 맡는 일 |
| --- | --- |
| `data/models/` | 테이블 정의 전부. 주제별 파일로 나눕니다 (`personas.py`, `practice.py`, `chat_end.py` …). |
| `data/repositories/` | 조회·저장 함수. SQL과 flush만 하고 commit·rollback은 하지 않습니다. |
| `data/uow.py` | 작업 단위. 트랜잭션 하나를 열고 저장소들을 묶어 줍니다. |

- 같은 테이블에 쓰는 함수는 한 벌만 둡니다. 예를 들어 페르소나 새 버전은 온보딩과 말투 추출이 모두 `personas.add_version()` 하나로 저장합니다. "최신 버전 + 1"과 동시 저장 방지 규칙이 이 함수 한 곳에만 있게 하기 위해서입니다.
- 여러 기능이 쓰는 개념(페르소나 등)은 저장소가 ORM 행 대신 `domain` 모델로 바꿔 돌려줍니다.
- 가드레일 기록(`guardrail_traces`)도 여기에 둡니다. `infra/guardrail`은 검사·처리 결과만 돌려주고, 기록은 서비스가 저장소로 남깁니다.
- Alembic은 `app.data.models`만 import하면 모든 테이블을 봅니다.

### 커밋하는 곳

커밋하는 곳은 맥락마다 정해져 있습니다.

| 맥락 | 세션 | 커밋하는 곳 |
| --- | --- | --- |
| 일반 요청 | `Depends(get_db)` | 서비스가 `uow`로 정합니다. 라우트는 커밋하지 않습니다. |
| 스트리밍 | `get_db(scope="request")` | 서비스가 단계마다 합니다 (내 메시지 저장 / 답변 저장). |
| 백그라운드 | 실행기가 새로 엽니다 | 실행기가 합니다 ([7절](#7-백그라운드-작업)). |

**잠금이나 열린 트랜잭션을 쥔 채 LLM을 부르지 않습니다.** 잠금은 짧게 두 번 잡고, LLM은 그 사이에 부릅니다.

```python
async with uow() as tx:                       # 잠금 → 턴 예약 → 커밋
    turn = await tx.chat_end.reserve_turn(req)

text = await llm.complete_text("chat-end-message", ...)   # 잠금 없음

async with uow() as tx:                       # 잠금 → 예약 확인 → 저장 → 커밋
    await tx.chat_end.finish_turn(turn, text)
```

나머지 규칙입니다.

- "진행 중인 것은 하나만"은 DB 부분 유니크 인덱스로 막습니다. 프로세스 메모리 집합(`set`, `dict`)으로 막지 않습니다.
- 같은 요청이 다시 오면 멱등 키(`request_id` 등)로 저장된 결과를 돌려줍니다.
- SAVEPOINT 안에서 넣다가 유니크 충돌이 나면 먼저 들어간 행을 다시 읽습니다. 그 행이 없으면 `Conflict`로 바꿉니다. 500으로 두지 않습니다.
- "최신 버전 + 1"로 새 버전 행을 쌓을 때는 잠금이나 유니크 충돌 처리를 같이 합니다.
- GET은 상태를 바꾸지 않습니다.
- 동시성 테스트는 PostgreSQL로 합니다. aiosqlite는 `FOR UPDATE`, advisory lock, pgvector를 재현하지 못합니다.

## 7. 백그라운드 작업

모든 백그라운드 작업은 `infra/jobs`로 시작합니다. 기능에서 `BackgroundTasks`나 `asyncio.create_task`를 직접 쓰지 않습니다.

```python
await jobs.submit("style_extraction", job.id)
```

| 구성 | 위치 | 맡는 일 |
| --- | --- | --- |
| 잡 저장소 | `data/repositories/jobs.py` | create, claim(pending → running), heartbeat, finish, 멈춘 작업 정리. 모두 조건부 UPDATE |
| `JobRunner` | `infra/jobs` | `submit(kind, job_id)`, `shutdown()`. 작업 종류별 실행 함수는 `main.py`에서 등록합니다. |
| `Sweeper` | `infra/jobs` | lifespan에서 주기적으로, 그리고 서버 시작 시 정리 함수를 부릅니다. 정리 함수는 `main.py`에서 넘겨받습니다. |

- 상태는 `pending → running → succeeded | failed`입니다.
- 상태를 바꿀 때는 `WHERE id AND attempt AND status`가 정확히 1행일 때만 씁니다. 다시 실행하면 `attempt`가 1 오르고, 예전 실행은 더 쓰지 못합니다.
- 멈춘 작업 판정은 Sweeper가 합니다. 조회(GET)에서 하지 않습니다.
- 실패한 작업을 계속 같은 입력으로 다시 돌리지 않게 재시도 횟수에 상한을 둡니다.
- 잡 테이블은 기능마다 따로 둡니다(`data/models`). 공통 컬럼(`status`, `attempt`, 하트비트 시각)은 믹스인으로 맞추고, 상태 전이와 소유권 확인은 잡 저장소 한 벌만 씁니다.
- 큐 서버(arq 등)는 넣지 않습니다.

## 8. 오류와 인증

```python
# core/errors.py
class DomainError(Exception):
    status = 400
    code = "bad_request"

class NotFound(DomainError):
    status = 404

class Conflict(DomainError):
    status = 409

class Unavailable(DomainError):
    status = 503
```

- 서비스는 `DomainError` 하위 예외를 던집니다. `main.py`의 전역 핸들러가 이것을 응답으로 바꿉니다.
- 같은 예외는 어느 경로에서든 같은 상태코드입니다.
- `api.py` 밖(`service.py`, `data`, `infra`, `domain`, `core`)에서는 `HTTPException`을 던지지 않습니다.
- 의존성 단계의 실패(모델 로드 실패 등)도 `Unavailable`(503)로 바꿉니다.
- 서버를 시작할 때 `INTERNAL_API_KEY`나 `LIVENESS_TOKEN_SECRET`이 비었거나 기본값이면 경고하거나 시작을 거부합니다.
- 인증은 라우터 공통 의존성으로 겁니다. 공개 경로(`/health` 등)는 따로 만든 라우터에 둡니다. 모든 경로에 키를 걸어도 되는지는 아직 모릅니다 ([15절](#15-정해지지-않은-것) 3번).

## 9. 설정

```python
class GuardrailSettings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="GUARDRAIL_")
    mode: Literal["off", "shadow", "enforce"] = "shadow"
    enforce_percent: int = 100

class Settings(BaseSettings):
    llm: LLMSettings
    guardrail: GuardrailSettings
    ...
```

- `Settings`를 묶음별로 나눕니다(LLM, 메모리, 연습대화, 시뮬레이션, 비전, 가드레일).
- 환경 변수 이름은 그대로 둡니다.
- `os.environ`을 직접 읽지 않습니다. 모든 설정은 `Settings`를 거칩니다.
- 순수 함수 안에서 `get_settings()`를 부르지 않습니다. 필요한 값은 인자로 받습니다.
- 새 환경 변수를 만들면 `.env.example`에도 같이 추가합니다.

## 10. 버전 차이는 부품으로

버전마다 폴더를 복제하지 않습니다. 뼈대는 한 벌만 두고, 달라지는 부분만 부품으로 바꿔 끼웁니다. 조립은 라우트에서 합니다.

```text
features/practice/
  service.py    스트림·저장·가드레일 한 벌
  engines.py    답변 엔진:  MainLLM | SlmCells
  context.py    맥락 부품:  NoMemory | UserMemory

/v1/practice → Service(MainLLM, NoMemory)
/v2/practice → Service(SlmCells → MainLLM, UserMemory)
```

말투 추출은 분석기(점수 4개 / 15차원)를, 시뮬레이션은 실행 방식을 부품으로 뺍니다. v1 경로를 아예 만들지 않을지는 아직 모릅니다 ([15절](#15-정해지지-않은-것) 1번).

## 11. 프로세스 메모리 상태

서버 프로세스가 늘어나도 맞게 동작해야 합니다.

- 상호 배제와 중복 방지는 DB로 합니다.
- 동시 실행 상한이 꼭 필요하면 DB 카운트나 advisory lock으로 합니다.
- 프로세스마다 따로 있어도 되는 것(SLM 헬스 플래그, 세마포어, 모델 싱글톤)은 이름이나 주석에 "프로세스 단위"라고 밝힙니다.

## 12. 도구로 거는 규칙

### Ruff: 금지 import

`pyproject.toml`에 추가합니다. 편집기에 오류로 뜨므로 Tab도 이 오류를 봅니다. Cursor에 Ruff 확장이 깔려 있어야 편집기에 표시됩니다.

```toml
[tool.ruff.lint]
extend-select = ["TID251"]

[tool.ruff.lint.flake8-tidy-imports.banned-api]
"openai".msg = "LLM은 app.infra.llm 으로만 부른다"
"fastapi.HTTPException".msg = "api.py 밖에서는 DomainError 를 던진다"

[tool.ruff.lint.per-file-ignores]
"app/infra/llm/**" = ["TID251"]
"app/features/*/api.py" = ["TID251"]
```

작은 예제로 확인한 결과입니다. 기능 폴더의 `openai` import와 `core`의 `HTTPException`은 오류가 납니다. `infra/llm`과 `features/*/api.py`에서는 허용됩니다. 다만 허용한 파일에서는 두 규칙이 모두 풀립니다. 예를 들어 `infra/llm` 안에서는 `HTTPException`도 막히지 않습니다.

### import-linter: 의존 방향

> 아직 돌려 보지 않은 설정입니다. `import-linter`를 dev 의존성에 추가한 뒤 `uv run lint-imports`로 확인하세요. 아직 없는 패키지를 계약에 적으면 오류가 날 수 있으니, 계약은 해당 패키지를 만들 때 하나씩 넣습니다.

```toml
[tool.importlinter]
root_package = "app"
include_external_packages = true

[[tool.importlinter.contracts]]
name = "domain 은 pydantic 외에 아무것도 모른다"
type = "forbidden"
source_modules = ["app.domain"]
forbidden_modules = ["app.core", "app.data", "app.infra", "app.features", "sqlalchemy", "fastapi", "openai"]

[[tool.importlinter.contracts]]
name = "data 는 domain·core 만 쓴다"
type = "forbidden"
source_modules = ["app.data"]
forbidden_modules = ["app.infra", "app.features", "fastapi", "openai"]

[[tool.importlinter.contracts]]
name = "infra 는 data·domain·features 를 모른다"
type = "forbidden"
source_modules = ["app.infra"]
forbidden_modules = ["app.data", "app.domain", "app.features"]

[[tool.importlinter.contracts]]
name = "core 는 위 계층을 모른다"
type = "forbidden"
source_modules = ["app.core"]
forbidden_modules = ["app.data", "app.infra", "app.domain", "app.features"]

[[tool.importlinter.contracts]]
name = "기능끼리 import 하지 않는다"
type = "independence"
modules = [
    "app.features.cards",
    "app.features.chat_end",
    # 기능 폴더를 만들 때마다 추가
]
```

import-linter는 명령줄과 CI에서 검사합니다. 편집기에는 뜨지 않습니다. `_` 이름 import 금지([3절](#3-의존-방향) 6번)는 두 도구 모두 막지 못하므로 리뷰에서 봅니다.

## 13. Cursor Tab으로 짤 때

1. **기준 기능 하나를 손으로 끝까지 짭니다.** 그다음 기능부터는 Tab이 그 모양을 따라 제안합니다. 처음 만든 기능의 모양이 이후 코드 전체에 퍼지므로 이 기능은 꼼꼼하게 짭니다.
2. **파일 맨 위 독스트링에 그 파일의 규칙을 한두 줄 적습니다.** Tab은 주변 코드를 보므로, 같은 파일 안의 규칙은 제안에 반영될 수 있습니다.
   ```python
   """채팅 종료 저장소. SQL과 flush만 한다. commit·rollback 하지 않는다."""
   ```
3. **시그니처와 타입을 먼저 쓰고, 몸통은 Tab으로 채웁니다.** 갈아끼울 부품은 `Protocol`로 계약부터 정합니다.
4. **제안을 받아들이기 전에 확인합니다.**
   - [ ] 라우트에서 커밋하지 않는가
   - [ ] 기능 폴더에서 SQL을 짜거나 테이블을 정의하지 않는가
   - [ ] `openai`를 직접 import하지 않는가
   - [ ] 다른 기능 폴더를 import하지 않는가
   - [ ] `_`로 시작하는 이름을 모듈 밖에서 가져오지 않는가
   - [ ] 잠금이나 트랜잭션 안에서 LLM을 부르지 않는가
   - [ ] GET에서 상태를 바꾸지 않는가

## 14. 만드는 순서

| 순서 | 만드는 것 | 이유 |
| --- | --- | --- |
| 1 | `core` (config, db, errors + 핸들러, security), `data` 뼈대 (uow, 잡 공통 컬럼), `main.py`와 `/health`, Ruff·import-linter·pytest 설정, 기존 서버 OpenAPI 스키마 확보와 비교 테스트 | 모든 기능이 기대는 바닥입니다. 비교 테스트는 [1절](#1-바꾸지-않는-것)을 지키는지 기능마다 확인합니다. |
| 2 | `infra/llm` (정책 표, 통로, 재시도, Langfuse) + 가짜 LLM 테스트 | LLM 기능을 만들기 전에 통로가 있어야 합니다. |
| 3 | `features/cards` | LLM이 없는 작은 기능이라 계층 나누기를 연습하기 좋습니다. |
| 4 | `infra/guardrail` + `features/chat_end` | 기준 기능 후보입니다. 페르소나에 의존하지 않고, LLM 통로·잠금 분리·멱등 키·가드레일이 모두 들어갑니다. |
| 5 | `domain/persona` + `features/onboarding` | 연습대화·시뮬레이션이 페르소나를 읽기 전에 있어야 합니다. |
| 6 | `infra/jobs`, 잡 저장소, `infra/embedding` + `features/style_extraction`, `features/memory` | 잡 테이블을 쓰는 기능들입니다. |
| 7 | `features/practice`, `domain/matching` + `features/simulation` | 페르소나와 메모리가 있어야 합니다. |
| 8 | `infra/vision` + `features/profile_trust` | 다른 기능과 독립적이라 언제 해도 됩니다. |

기능을 만들 때마다 그 기능이 쓰는 테이블과 저장소 함수를 `data/`에 같이 추가합니다.

## 15. 정해지지 않은 것

| # | 질문 | 기다리는 작업 |
| --- | --- | --- |
| 1 | 백엔드가 `/v1/practice`, `/v1/simulation`, `/v1/simulation_old`, `/v1/persona-extraction`을 아직 부르나? 안 부르면 v1은 만들지 않고, 부르면 부품으로 v1을 만듭니다. | 연습대화·시뮬레이션·말투 추출의 v1 경로 ([10절](#10-버전-차이는-부품으로)) |
| 2 | 운영 컨테이너(프로세스)는 몇 개인가? 늘릴 계획이 있나? | 상한 처리 방식 ([11절](#11-프로세스-메모리-상태)) |
| 3 | 백엔드 말고 이 서버를 직접 부르는 곳이 있나? 모든 라우트에 내부 키를 걸어도 되나? | 라우터 공통 인증 ([8절](#8-오류와-인증)) |
| 4 | 응답 JSON 필드나 오류 `detail` 형식을 바꿔도 되나? 그때까지는 기존 형식을 지킵니다. | 오류 핸들러의 응답 형식 ([1절](#1-바꾸지-않는-것), [8절](#8-오류와-인증)) |
| 5 | 말투 추출 v1·v2가 같은 사용자에게 동시에 도는 것을 막을까? 1번 답에 따라 필요 없어질 수 있습니다. | 말투 추출 잡 테이블 ([7절](#7-백그라운드-작업)) |
| 6 | ~~기능이 다른 기능의 데이터를 읽거나 쓸 때 어디를 거칠까?~~ **결정됨 (2026-11-28)**: 테이블과 SQL을 전부 `data/`에 둡니다. 아래 기록을 보세요. | — |

### 6번 결정 기록

설명서의 목표 구조에는 "기능끼리 import하지 않는다"와 "기능이 자기 테이블을 소유한다"는 규칙이 같이 있었습니다. 그런데 기능끼리 데이터를 주고받는 경우가 많아서 두 규칙을 함께 지킬 수 없었습니다. 설명서 부록 B 기준으로 이런 접근이 있습니다.

| 접근하는 기능 | 대상 테이블 (처음 만드는 기능) | 하는 일 |
| --- | --- | --- |
| 연습대화, 시뮬레이션 | `personas` (온보딩) | 읽기 |
| 말투 추출 | `personas` (온보딩) | 새 버전 행 쓰기 |
| 말투 추출 | `practice_messages` (연습대화) | 반영 표시 쓰기 |
| 사용자 메모리 | `onboarding_sessions`·`onboarding_turns` (온보딩), `practice_messages` (연습대화) | 읽기 |
| 연습대화, 시뮬레이션 | `user_persona_core`·`user_persona_fact` (사용자 메모리) | 읽기 ([10절](#10-버전-차이는-부품으로)의 `UserMemory`) |
| 온보딩 | 사용자 메모리 | 확정 뒤 메모리 업데이트 호출 |

그래서 테이블 소유 규칙을 버리고, 테이블과 SQL을 전부 `data/`로 모으기로 했습니다. 기능은 서로 import하지 않고 `data`만 바라봅니다. 쓰기 규칙이 흩어지지 않게, 같은 테이블에 쓰는 함수는 한 벌만 둡니다 ([3절](#3-의존-방향) 7번). 설명서가 `domain/persona`에 두려던 `lookup.py`(DB 사용)도 `data/repositories`로 옮깁니다.

검토했던 다른 안입니다.

- **Protocol로 주입**: 규칙은 지켜지지만 접근마다 계약·구현·조립 코드가 늘어납니다.
- **domain에 예외 두기**: "`domain`은 DB를 모른다"는 규칙이 깨집니다.
- **공유하는 테이블만 따로 모으기**: 두 번째 기능이 테이블을 쓰기 시작할 때마다 옮겨야 합니다.

**남은 것**: 온보딩이 확정 뒤 메모리 업데이트를 부르는 것은 데이터가 아니라 "호출"이라 `data`로 풀리지 않습니다. `jobs.submit("memory_update", ...)`처럼 잡 종류 이름으로 넘기면 import 없이 할 수 있습니다 (제안).
