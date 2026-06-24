# 테스트 지원 포털(Test Support Portal) 명세서 — 3주 축소판

> **문서 성격**: 7/15 해커톤 완주를 목표로 **범위를 핵심 1개로 좁힌** 실행 명세다.
> 기존 as-built 스펙(`spec.md`)에서 "운영↔개발 AI 비교 / 테스트케이스 자동생성 / 이력·아키텍처·리포트 탭"을 **이번 3주엔 안 함**으로 빼고,
> **크롤 → AI 페이지 평가** 한 흐름이 끝까지 도는 것에 집중한다.
> 작성일: 2026-06-24 · 목표: 7/15 · 팀: 3명 × 하루 1시간(누적 ~50시간)

---

## 0. 이번 3주의 핵심 (먼저 읽기)

**딱 하나만 된다면: "URL 등록 → 크롤 → AI 페이지 평가 → 결과 확인"이 끝까지 도는 것."**

- **주인공**: Claude로 페이지를 평가해 URL별 결과를 채우는 흐름(`evaluate_page`).
- **안전망**: API 키가 없거나 외부 호출이 막혀도 **건강성 점검(`health_check`)은 항상 동작** → 데모가 안 끊긴다.
- **7/15 성공 기준 (이게 되면 성공)**:
  1. mock 사이트(`:10002`)를 등록하면 크롤이 `done`이 되고 사이트 트리가 보인다.
  2. 테스트를 돌리면 URL별 결과 테이블이 `pass/fail/blocked`로 채워진다.
  3. 키가 있으면 상위 페이지에 **AI 평가 코멘트**가 붙고, 키가 없으면 건강성 결과만으로도 같은 화면이 끝까지 돈다.

> 위 세 장면이 **한 번의 데모로 끊김 없이** 재생되면 완주. 그 외 기능은 모두 후순위.

---

## 1. 배경 / 문제 / 사용자

### 사용자 (Who)

**대상**: 농협 계열 IT의 **QA 담당자 1인** — 운영(PROD)·개발(DEV) 두 환경에 같은 웹 시스템이 배포되며, 릴리스 전 "개발에 올린 게 운영과 같은 수준으로 잘 떠 있나"를 점검해야 한다.
**지금 방식**: 사이트 구조를 직접 클릭하며 파악하고, 페이지마다 깨진 링크·이미지·alt 누락을 눈으로 확인하고, 엑셀 체크리스트에 수기로 기록한다. 페이지가 수십 개면 한 환경 점검에만 반나절이 걸리고, 빠뜨리는 페이지가 생긴다.
**이 포털이 바꾸는 것**: URL만 등록하면 크롤·점검·(키 있으면) AI 평가가 자동으로 돌아 URL별 결과 저장소를 채운다. "반나절 수기 점검"이 "등록 후 결과 확인"으로 줄어든다.

### 해결 흐름 (4→3단계로 축소)

1. **시스템 + 환경 URL 등록** →
2. 백그라운드가 사이트를 **크롤**해 구조를 **트리**로 시각화 →
3. 페이지별로 **건강성 점검(키 불필요) + AI 평가(키 있으면)** 를 돌려 **URL별 결과 저장소**를 채운다.

핵심 데이터는 `(environment_id, url)` 키로 보존되는 **TestResult(URL별 결과 저장소)** 이며, 사이트맵·결과 화면이 모두 이 저장소를 읽는다.

---

## 2. 목표 / 범위 밖

### 목표 (Goals)

- 시스템·환경을 등록하면 환경별 크롤이 비동기로 돌아 사이트 트리를 만든다.
- 크롤된 페이지에 대해 **API 키 없이도** 건강성 점검(HTTP 상태·깨진 링크/이미지·alt 누락 등)을 수행한다.
- 키가 있으면 상위 페이지를 **Claude로 AI 평가**한다.
- 재크롤/재실행해도 URL별 결과가 **보존**되며, 자동 엔진과 사람의 수동 입력이 같은 저장소에 공존한다.
- 진행 상태(pending/running/done/error)와 테스트 진행률을 폴링으로 노출한다.

### 범위 밖 (Non-goals) — 이번 3주엔 **안 함**

- 🚫 **운영↔개발 AI 비교 전체** — `/compare`·`/compare-run`, `CompareRun` 모델, compare 탭, `comparator.py`. *가장 큰 덩어리이므로 통째로 제외.* (→ 이로써 "동기/비동기 경로 단일화" 미해결 질문도 자동 소멸)
- 🚫 **테스트케이스 자동 생성/분류** (test-cases 탭, `lib/testcases.js`).
- 🚫 **이력 / 아키텍처 / 전역 리포트** 탭 — 집계는 results 화면 상단 요약 한 줄로만.
- 🚫 인증/권한/멀티테넌시 (외부 오픈 바인딩 주의 → §8).
- 🚫 외부 CI/이슈 트래커 연동. 결과는 SQLite 단일 파일에만.
- 🚫 Alembic 등 정식 마이그레이션 — `main.py::_migrate()`의 수작업 ALTER가 전부.

> **"안 함"의 코드는 지우지 않아도 된다.** 라우팅/탭에서 **숨기고**, 데모 경로에서 빼는 것으로 충분하다. 시간이 남으면 그때 다시 켠다.

---

## 3. 사용자 시나리오 (데모 경로 = 이 순서 하나로 고정)

| 단계 | 사용자 행동                   | 시스템 반응                                  | 탭/화면                         |
| ---- | ----------------------------- | -------------------------------------------- | ------------------------------- |
| 1    | 시스템 등록(이름·환경 URL들) | 환경별 크롤 동시 스케줄                      | `#/systems/new` → SystemForm |
| 2    | 진행 확인                     | 크롤 status pending→running→done           | overview / sitemap              |
| 3    | 사이트 구조 확인              | 경로 트리, 노드 클릭 시 상세                 | sitemap (NodeDetailPanel)       |
| 4    | 자동/AI 테스트 실행           | 건강성 점검(+키 있으면 AI 평가), 진행률 폴링 | results                         |
| 5    | 결과 확인                     | URL별 status·상세, 상단 집계 요약           | results                         |
| 6    | 수동 보정                     | 특정 URL status/메모 덮어쓰기                | sitemap 상세 패널               |

> **발표 데모는 위 1→5만 탄다.** mock 운영 사이트(`:10002`) 하나를 등록 → 크롤 done → 테스트 → 결과. 키가 있으면 4에서 AI 코멘트까지 보여준다.

---

## 4. 데이터 모델

**SQLite 단일 파일** `backend/test_support.db`, SQLAlchemy 2.0(`models.py`).

```
System 1—N Environment
Environment 1—1 CrawlResult
Environment 1—1 TestRun
Environment 1—N TestResult        ← (environment_id, url) 키, 재크롤/재실행에도 보존
```

> `CompareRun`은 이번 범위에서 사용하지 않는다(테이블은 남겨두되 안 씀).

### 테이블 / 컬럼

**System** — `id, name, description, created_at`
**Environment** — `id, system_id(FK), name, url, render_js(bool), crawl_depth(int|null), max_pages(int|null)`

> null이면 크롤러 기본값. 환경별 크롤 한도 오버라이드.

**CrawlResult** — `id, environment_id(FK), status, tree_json, page_count, error, crawled_at`

> `status ∈ {pending, running, done, error}`. `tree_json`이 사이트 구조 트리.

**TestRun** (1회 실행/집계) — `id, environment_id(FK), status, error, ai_enabled, pages_total, done_count, pass_count, fail_count, blocked_count, ai_summary_json, started_at, finished_at`

> 진행률 폴링용 집계. `ai_enabled`는 이번 실행에서 Claude 평가가 돌았는지.

**TestResult** (URL별 결과 저장소) — `id, environment_id(FK), url, status, note, tester, detail_json, updated_at`

> `status ∈ {pass, fail, blocked, untested}`. `tester`는 `"AI"` 또는 사람 이름.
> `detail_json`에 자동 점검 상세(http_status, load_ms, issues[], ai{}). **이 저장소가 사이트맵/결과의 단일 소스.**

### status enum 요약

| 영역              | 값                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| 크롤/테스트 진행  | `pending` · `running` · `done` · `error` (API 상태에선 `idle`/`scheduled` 추가) |
| URL별 테스트 결과 | `pass` · `fail` · `blocked` · `untested`                                            |

### 마이그레이션

정식 도구 없음. `main.py::_migrate()`가 누락 컬럼(예: `environments.render_js`, `crawl_depth`, `max_pages`, TestRun 집계 컬럼)을 가볍게 `ALTER`.

---

## 5. API 명세

모든 경로는 `/api` 프리픽스. 백엔드 FastAPI `:10001`, 문서 `/docs`. 비동기 작업은 `BackgroundTasks`. 스키마는 `schemas.py` 기준.

### 시스템 CRUD

| 메서드 | 경로                  | 상태 | 요청             | 응답                                      |
| ------ | --------------------- | ---- | ---------------- | ----------------------------------------- |
| GET    | `/api/systems`      | 200  | —               | `list[SystemOut]`                       |
| POST   | `/api/systems`      | 201  | `SystemCreate` | `SystemOut` (+ 환경별 크롤 동시 스케줄) |
| GET    | `/api/systems/{id}` | 200  | —               | `SystemOut`                             |
| PUT    | `/api/systems/{id}` | 200  | `SystemUpdate` | `SystemOut`                             |
| DELETE | `/api/systems/{id}` | 204  | —               | —                                        |

- **POST**: 등록 직후 `run_crawls_concurrently`로 환경별 크롤 동시 실행.
- **PUT**: URL/render 옵션이 바뀐 환경과 신규 환경만 재크롤. `id` 빠진 환경은 cascade 삭제.
- `SystemCreate { name, description="", environments: [EnvironmentCreate] }`
- `EnvironmentCreate/Update { (id?), name, url, render_js=false, crawl_depth?, max_pages? }`

### 크롤

| 메서드 | 경로                             | 상태 | 응답                                                              |
| ------ | -------------------------------- | ---- | ----------------------------------------------------------------- |
| POST   | `/api/environments/{id}/crawl` | 202  | `{status:"scheduled"}`                                          |
| GET    | `/api/environments/{id}/crawl` | 200  | `CrawlDetail { status, page_count, error, crawled_at?, tree? }` |

> `render_js=true`면 `crawl_site_rendered`(Playwright), 아니면 `crawl_site`(정적). 결과 → `build_tree` → `tree_json`.
> **데모 기본은 정적 크롤(`render_js=false`).** Playwright는 안전망이 아니라 옵션 — 막히면 끄고 진행.

### 테스트 (URL별 결과 저장소) — **이번 작품의 주인공**

| 메서드 | 경로                                     | 상태 | 요청                      | 응답                                                                  |
| ------ | ---------------------------------------- | ---- | ------------------------- | --------------------------------------------------------------------- |
| POST   | `/api/environments/{id}/test`          | 202  | —                        | `{status:"scheduled", ai_available}` (크롤 미완료 시 **409**) |
| GET    | `/api/environments/{id}/test`          | 200  | —                        | `TestRunStatus`(진행률 폴링)                                        |
| GET    | `/api/environments/{id}/tests`         | 200  | —                        | `TestResultsResponse { results:[TestResultOut] }`                   |
| PUT    | `/api/environments/{id}/tests`         | 200  | `TestResultUpsert`      | `TestResultOut` (수동 덮어쓰기)                                     |
| POST   | `/api/environments/{id}/tests/run-one` | 200  | `RunOneRequest { url }` | `TestResultOut` (단건 즉시 실행)                                    |

- `run_test`: 크롤 트리에서 페이지 수집 → `health_check`(키 불필요) → 키 있으면 상위 `AI_PAGE_LIMIT`(기본 15) 페이지를 `evaluate_page`로 AI 평가(동시성 Semaphore 4) → `TestResult` upsert. 건강성 status(ok/warn/fail)를 프론트 status(pass/blocked/fail)로 환산.
- `TestRunStatus { status, error, ai_enabled, ai_available, pages_total, done_count, pass_count, fail_count, blocked_count, started_at?, finished_at?, ai_summary? }`
- `TestResultUpsert { url, status="untested"∈{pass,fail,blocked,untested}, note="", tester="" }` — status 검증 validator 존재.
- `TestResultOut { url, status, note, tester, updated_at?, detail? }`

### 헬스

| 메서드 | 경로            | 응답              |
| ------ | --------------- | ----------------- |
| GET    | `/api/health` | `{status:"ok"}` |

> ~~비교 (운영↔개발) `/compare`·`/compare-run`~~ → **이번 3주 범위 밖.** 라우트는 남겨도 데모/프론트에서 호출하지 않는다.

---

## 6. AI 동작 명세 + 사전 점검 (의존성 리스크)

모듈 `ai_tester.py`. 키는 `backend/.env`의 `ANTHROPIC_API_KEY`, 모델 기본값 `claude-opus-4-8`(`ANTHROPIC_MODEL`로 변경).

| 기능              | 키 필요 | 설명                                                                    |
| ----------------- | ------- | ----------------------------------------------------------------------- |
| `health_check`  | ❌      | HTTP 상태·깨진 링크/이미지·alt 누락,`render_js`면 콘솔 에러 수집    |
| `evaluate_page` | ✅      | 상위`AI_PAGE_LIMIT`(기본 15) 페이지를 Claude 평가. 동시성 Semaphore 4 |

- **Graceful degradation**: 키가 없어도 건강성 점검은 항상 동작한다. AI 평가만 비활성. `ai_available()`가 키 보유 여부를 알려주고 테스트 트리거 응답에 포함된다.
- Claude 응답은 `_parse_json`으로 코드펜스/잡텍스트를 벗겨 파싱.

### ⚠️ 시작 전 반드시 확인 (AI가 주인공이라 더 중요)

주인공 기능(③ AI 평가)이 외부 의존성을 타므로, **착수 1일차에 아래를 닫는다.** 하나라도 막히면 데모는 안전망(건강성)으로 전환한다.

| 점검                                                            | 막혔을 때                                                  |
| --------------------------------------------------------------- | ---------------------------------------------------------- |
| `ANTHROPIC_API_KEY` 발급/보유 여부                            | 없으면 → 건강성 점검만으로 데모(키는 발표 직전 확보 시도) |
| 개발 PC에서**외부 API 호출 가능**(사내망 차단 여부)       | 차단이면 → 개인망/외부 환경에서 데모                      |
| 패키지·도구**설치 권한** (FastAPI/SQLAlchemy/Playwright) | 없으면 → 정적 크롤만, Playwright 제외                     |
| 다룰 데이터**민감정보 여부**                              | 있으면 → mock 사이트(`:10002`)로만 데모                 |

---

## 7. 프론트엔드 / UI 명세 (8탭 → 4탭)

**React + Vite, 라우터 라이브러리 없음.** `App.jsx::parseRoute`가 `window.location.hash`를 파싱하는 해시 라우팅. 모든 백엔드 호출은 `src/api.js`의 `api` 객체에 집중(`/api` 상대경로 → Vite 프록시).

### 시스템 상세 탭 (4종 — 나머지는 숨김)

| 탭              | 역할                                                  | 상태                             |
| --------------- | ----------------------------------------------------- | -------------------------------- |
| overview        | 시스템 요약·크롤/테스트 상태                         | ✅ 유지                          |
| sitemap         | 크롤 트리, 노드 상세(NodeDetailPanel), 수동 결과 보정 | ✅ 유지                          |
| results         | URL별 결과 테이블 + 상단 집계 요약 한 줄              | ✅ 유지 (주인공 화면)            |
| settings        | 시스템 설정                                           | ✅ 유지                          |
| ~~test-cases~~ | ~~테스트케이스 자동 생성~~                           | 🚫 숨김                          |
| ~~compare~~    | ~~운영↔개발 비교~~                                  | 🚫 숨김                          |
| ~~runs~~       | ~~실행 이력~~                                        | 🚫 숨김(집계는 results 상단으로) |
| ~~reports~~    | ~~리포트 집계~~                                      | 🚫 숨김                          |

> 전역 라우트 중 `#/history` · `#/reports` · `#/architecture` 도 이번엔 메뉴에서 숨긴다. 데모 동선은 `#/systems/new` → `#/systems/{id}`(overview→sitemap→results)로 단순화.

### 디자인 시스템 (NHQA 브랜드) — 그대로 유지

`src/styles.css`의 CSS 커스텀 프로퍼티 토큰 + `.design-sync` 프리미티브.

**핵심 토큰**: 브랜드 그린 `--color-primary`=`#00A651`, QA 블루 `--color-accent-blue`=`#2563EB`, 성공/경고/위험 `#16B364`/`#D97706`/`#DC2626`, PROD `#6D28D9`·DEV `#2563EB`, `--radius`=`14px`.
폰트: `"Inter", -apple-system…` / 모노 `"SF Mono", ui-monospace, Menlo`.

**재사용 프리미티브**(`.design-sync/config.json`, `window.NHDS`): `Badge`, `EnvironmentBadge`, `StatCard`, `StatusSummaryBanner`, `SummaryCards`, `EmptyState`, `NHLogo`. 필터: `SegmentedControl`, `FilterDropdown`, `SortHeader`.

### 상태 매핑

| 결과 status        | 배지               | 색                 |
| ------------------ | ------------------ | ------------------ |
| pass / done        | `.badge-pass`    | 초록               |
| fail / error       | `.badge-fail`    | 빨강               |
| blocked / warning  | `.badge-warning` | 앰버               |
| untested / pending | `.badge-pending` | 회색(pending 펄스) |
| running            | `.badge-running` | 초록(펄스)         |

환경 자동판별(`lib/qa.js::envKind`): name/url에 `운영·prod·live·상용`→**PROD**, `개발·dev·stag·qa·test·local`→**DEV**, 그 외 **ENV**.

### lib 유틸 (재사용)

`lib/qa.js`(`envKind`,`rateTone`,`aggregateTests`,`sumAggregates`,`flattenPages`), `lib/result.js`, `lib/datetime.js`(KST), `lib/url.js`, `lib/settings.js`. *`lib/testcases.js`는 이번 범위에서 미사용.*

---

## 8. 기술적 접근 / 모듈 역할

### 백엔드 모듈

- `crawler.py` — same-site 판정(`tldextract`, localhost·IP는 netloc 일치), `normalize_url`, robots.txt+sitemap.xml 시드, BFS(`max_pages=80, max_depth=3`), `build_tree`. `tldextract` 번들 스냅샷으로 오프라인 동작.
- `crawler_render.py` — Playwright(Chromium) 렌더 크롤(느림, 옵션). **데모 기본 아님.**
- `ai_tester.py` — `collect_pages`, `health_check`, `evaluate_page`, `_parse_json`.
- `database.py` — engine/SessionLocal/Base/get_db.
- `main.py` — 라우트 + `_migrate()` + 백그라운드(`run_crawl`, `run_crawls_concurrently`, `run_test`).
- ~~`comparator.py`~~ — 이번 범위 미사용.

### 백그라운드 작업 관례

- 새 `SessionLocal()`을 열고 `finally`에서 닫는다(요청 세션과 분리).
- 실패는 예외를 던지지 않고 해당 레코드의 `status="error"` + `error`에 기록해 노출.

### 포트 규약 (반드시 준수 — 데모 경로 고정)

이 앱은 **10000~10010만** 사용하고 `0.0.0.0`에 바인딩한다.

| 서비스            | 포트                                       |
| ----------------- | ------------------------------------------ |
| Frontend (Vite)   | `:10000` (`/api` → `:10001` 프록시) |
| Backend (FastAPI) | `:10001` (`/docs`)                     |
| Mock 운영 / 개발  | `:10002` / `:10003`                    |

`mock-sites/serve.py`(stdlib `ThreadingHTTPServer`, py3.7+), `./run.sh`가 한 번에 기동.

> **README 포트(8000/5173)는 잘못이다. 10000/10001로 통일**하고 데모는 이 포트만 쓴다(미해결 질문 #1 종결).

---

## 9. 영향 / 리스크

- **범위(최대 리스크)** — 누적 ~50시간. AI 평가 한 흐름에 집중하고 나머지는 숨긴다(§2).
- **AI 의존성** — 키/사내망/설치 권한. 1일차 §6 점검표로 닫고, 막히면 건강성 안전망으로 전환.
- **막힘 단일 경로** — "AI에게 물어봄"만으로 안 풀리는 영역(Playwright·비동기)은 **데모 기본에서 제외**해 학습 곡선 리스크를 낮춤.
- **외부 오픈 바인딩** — `0.0.0.0` + 인증 없음 → 신뢰된 네트워크에서만.
- **SQLite 단일 파일** — 동시 쓰기/규모 한계. 백업은 파일 복사.
- **CORS** — Vite 프록시로 동일 출처라 무방. 직접 호출 추가 시 손봐야 함.

---

## 10. 검증 방법

```bash
# 백엔드 테스트
cd backend && source .venv/bin/activate && python -m pytest -q

# 키 없이 전체 흐름 시연 (mock 사이트)
./run.sh                       # 10000/10001/10002/10003 기동
#  → 시스템 등록(운영 :10002) → 크롤 done → 테스트(건강성만) → results 확인
#  → GET /api/health, /docs 확인
```

- **데모 합격선(7/15)**: §0 성공 기준 1~3이 끊김 없이 재생.
- **AI 경로**: `backend/.env`에 `ANTHROPIC_API_KEY` 설정 시 results에 AI 코멘트 표시 확인.
- **수동 시나리오**: §3 6단계를 탭 따라 진행(overview→sitemap→results).

---

## 11. 미해결 질문 (대부분 종결됨)

- ✅ **README 포트 불일치** → 10000/10001로 통일(§8).
- ✅ **CompareRun vs compare** → 비교 기능 자체를 범위 밖으로 빼서 종결(§2).
- ⬜ **AI 키/사내망/설치 권한** → 1일차 §6 점검표로 확정 필요(데모 가능 여부를 가르는 핵심).
- ⬜ **현재 구현이 어디까지 도는지** → 착수 시 §0 성공 기준 1~3을 실제로 돌려 확인.
- ⬜ `detail_json` / `ai_summary_json` 내부 스키마는 코드에서 동적 구성(키 수준만 기재).

---

### 핵심 변경 요약

1. **범위를 "크롤 → AI 페이지 평가" 한 흐름으로 축소** — 운영↔개발 비교, 테스트케이스 자동생성, 이력/아키텍처/리포트 탭을 **이번 3주엔 안 함**으로 이동.
2. **8탭 → 4탭**(overview · sitemap · results · settings), 데모 동선 단일화.
3. **§0에 "7/15 성공 기준" 신설** — 무엇이 되면 완주인지 명시.
4. **사용자(Who) 구체화** — QA 담당자 1인의 현행 고생→줄어드는 모습으로 발표 스토리 강화.
5. **AI 의존성 1일차 점검표(§6) + 포트 10000/10001 통일** — 미해결 질문(포트·compare 경로) 종결, 데모 안정성 확보.
