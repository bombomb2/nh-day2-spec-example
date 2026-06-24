# PRD: 테스트 지원 포털 — 크롤 → AI 페이지 평가 한 흐름 (3주 축소판)

Status: ready-for-agent
출처: `final_feedback.md` (작성일 2026-06-24, 목표 7/15, 팀 3명 × 1시간/일 ≈ 누적 50시간)

---

## Narrative (네러티브)

> 농협 계열 IT의 한 QA 담당자는 릴리스 때마다 같은 질문 앞에 선다 — **"개발에 올린 게 운영과 같은 수준으로 멀쩡히 떠 있나?"** 지금은 사이트를 직접 클릭해 구조를 파악하고, 페이지마다 깨진 링크·이미지·alt 누락을 눈으로 훑어 엑셀에 수기로 적는다. 페이지가 수십 개면 한 환경 점검에만 반나절이 가고, 사람이 하다 보니 매번 빠뜨리는 페이지가 생긴다. 진짜 문제는 "점검이 느리다"가 아니라 **"운영과 개발이 같은 수준이라고, 빠짐없이·같은 기준으로 확인했다"는 신뢰가 서지 않는다**는 것이다. 이 포털은 그 동등성 점검을 자동화로 푼다 — URL만 등록하면 크롤로 사이트 트리를 만들고, 페이지마다 건강성 점검(키 불필요)으로 깨짐을 잡고, 키가 있으면 Claude가 한 단계 더 들어가 **'사용자가 보기에 이 페이지가 제대로 떴는지, 페이지 목적대로 동작하는지, 에러·이상 텍스트는 없는지'**를 판정한다. 핵심 베팅은 둘이다 — ① **AI 평가는 깨진 링크 너머의 '의미·목적 수준 정상성'을 보는 화룡점정이지만, 키·사내망이 막혀도 건강성 안전망으로 점검과 데모가 끝까지 완결된다**, ② **자동 점검과 사람의 수동 판단이 같은 URL별 저장소에 공존한다.** 이번 3주는 운영↔개발 비교 기능까지 가진 않지만, **'운영=개발 동등성을 신뢰할 수 있게 점검한다'는 큰 그림을 향한 첫걸음**이다. 성공의 모습은 단순하다: "반나절 수기 점검"이 **"등록 후 결과 확인"**으로 줄고, 등록→크롤→테스트→결과가 한 번의 데모로 끊김 없이 재생된다.

**구성 요소**

- **대상**: 농협 계열 IT의 QA 담당자 1인 — 운영·개발 두 환경에 같은 웹 시스템이 배포되고, 릴리스 전 동등성을 점검해야 하는 사람. 현재는 클릭+육안+엑셀 수기. [명시]
- **진짜 문제**: 수기 점검의 누락·비일관성에서 오는 불신 — "운영=개발임을 빠짐없이, 같은 기준으로 확인했다"는 확신이 서지 않는다. [일부 명시 / 일부 추론]
- **맥락·타이밍**: 7/15 해커톤(3주·3명·누적 50시간)이라는 실행 계기. *시장·기술 변화로서의 시의성은 약함 — 네러티브상 가장 빈 요소로 남겨둔다.* [명시(해커톤) / 그 외 없음]
- **핵심 관점·베팅**: ① AI는 '의미·목적 수준 정상성'을 보는 부가가치이되 흐름의 전제가 아니다(graceful degradation), ② 자동·수동이 단일 저장소에 공존. [확인됨]
- **해결 방향**: URL 등록 한 번 → 백그라운드 크롤로 사이트 트리 → 페이지별 건강성 + (키 있으면) AI 평가 → `(environment_id, url)` 단일 저장소(TestResult)를 채우고 사이트맵·결과 화면이 이를 읽음. [명시]
- **성공의 모습**: "반나절 수기"→"등록 후 결과 확인". 7/15엔 등록→크롤 done→테스트→pass/fail/blocked 결과(키 있으면 AI 코멘트)가 끊김 없이 한 데모로. [명시]

**네러티브 무게중심**: 이번 3주는 *한 환경을 빠짐없이 점검하는 신뢰*를 완성하되, 그것을 **운영=개발 동등성**이라는 더 큰 목표를 향한 첫걸음으로 위치시킨다. (운영↔개발 비교 자동화는 범위 밖 → 후속 확장에서 합류.)

**남은 약점(의도적 보류)**: 맥락·타이밍의 '왜 지금'은 해커톤 일정 외 근거가 없다. 제품을 실제 도입으로 끌고 갈 땐 "릴리스 빈도/환경 수/조직 변화" 중 무엇이 이 문제를 지금 시급하게 만드는지 보강 필요.

---

## Problem Statement

농협 계열 IT의 **QA 담당자**는 같은 웹 시스템이 **운영(PROD)·개발(DEV)** 두 환경에 배포될 때, 릴리스 전 "개발에 올린 것이 운영과 같은 수준으로 정상 동작하는가"를 점검해야 한다.

지금은 사이트 구조를 직접 클릭하며 파악하고, 페이지마다 깨진 링크·이미지·alt 누락을 눈으로 확인한 뒤 엑셀 체크리스트에 수기로 기록한다. 페이지가 수십 개면 한 환경 점검에만 반나절이 걸리고, 빠뜨리는 페이지가 생긴다. 점검은 느리고, 일관성이 없으며, 누락이 발생한다.

## Solution

QA 담당자가 **시스템과 환경 URL만 등록**하면, 백그라운드가 사이트를 **크롤**해 구조를 **트리**로 보여주고, 페이지별로 **건강성 점검(API 키 불필요)** 과 (키가 있으면) **Claude 기반 AI 페이지 평가**를 자동으로 수행해 **URL별 결과 저장소(TestResult)** 를 채운다.

"반나절 수기 점검"이 **"등록 후 결과 확인"** 으로 줄어든다. 핵심 데이터는 `(environment_id, url)` 키로 보존되는 TestResult이며, 사이트맵 화면과 결과 화면이 모두 이 단일 저장소를 읽는다.

**이번 3주의 단일 목표:** "URL 등록 → 크롤 → AI 페이지 평가 → 결과 확인"이 **한 번의 데모로 끊김 없이** 끝까지 도는 것.

**7/15 성공 기준 (완주 정의):**
1. mock 사이트(`:10002`)를 등록하면 크롤이 `done`이 되고 사이트 트리가 보인다.
2. 테스트를 돌리면 URL별 결과 테이블이 `pass/fail/blocked`로 채워진다.
3. 키가 있으면 상위 페이지에 AI 평가 코멘트가 붙고, 키가 없어도 건강성 결과만으로 같은 화면이 끝까지 돈다.

## User Stories

1. QA 담당자로서, 점검할 시스템을 이름과 설명으로 등록하고 싶다. 그래야 여러 시스템을 한곳에서 관리할 수 있다.
2. QA 담당자로서, 한 시스템에 운영·개발 등 여러 환경 URL을 함께 등록하고 싶다. 그래야 환경별로 같은 점검을 적용할 수 있다.
3. QA 담당자로서, 시스템을 등록하는 즉시 환경별 크롤이 자동으로 시작되길 원한다. 그래야 별도 트리거 없이 점검 준비가 진행된다.
4. QA 담당자로서, 환경마다 크롤 깊이(`crawl_depth`)·최대 페이지(`max_pages`)·JS 렌더링(`render_js`) 옵션을 오버라이드하고 싶다. 그래야 사이트 규모/특성에 맞게 크롤 범위를 조절할 수 있다.
5. QA 담당자로서, 크롤 진행 상태(pending→running→done→error)를 폴링으로 확인하고 싶다. 그래야 언제 결과를 볼 수 있는지 안다.
6. QA 담당자로서, 크롤된 사이트 구조를 경로 트리로 시각화해 보고 싶다. 그래야 사이트 전체 구조를 한눈에 파악한다.
7. QA 담당자로서, 트리의 노드를 클릭해 해당 페이지의 상세(상태·점검 결과)를 보고 싶다. 그래야 특정 페이지를 깊이 들여다볼 수 있다.
8. QA 담당자로서, API 키가 없어도 건강성 점검(HTTP 상태·깨진 링크/이미지·alt 누락)이 항상 수행되길 원한다. 그래야 키 없이도 데모와 점검이 끊기지 않는다.
9. QA 담당자로서, API 키가 있으면 상위 페이지가 Claude로 AI 평가되길 원한다. 그래야 단순 건강성을 넘는 페이지 품질 코멘트를 얻는다.
10. QA 담당자로서, 테스트를 한 번 실행하면 페이지를 자동 수집해 건강성+AI 평가가 일괄 수행되길 원한다. 그래야 페이지마다 수기로 점검하지 않아도 된다.
11. QA 담당자로서, 테스트 진행률(pages_total / done_count / pass·fail·blocked count)을 실시간 폴링으로 보고 싶다. 그래야 진행 상황을 파악한다.
12. QA 담당자로서, URL별 결과를 테이블로 status(pass/fail/blocked/untested)와 함께 보고 싶다. 그래야 어느 페이지가 문제인지 빠르게 식별한다.
13. QA 담당자로서, 결과 화면 상단에서 집계 요약 한 줄(통과/실패/차단 수)을 보고 싶다. 그래야 환경 전체 건강도를 즉시 파악한다.
14. QA 담당자로서, 자동 점검이 틀렸거나 보완이 필요할 때 특정 URL의 status·메모를 수동으로 덮어쓰고 싶다. 그래야 사람의 판단을 결과에 반영한다.
15. QA 담당자로서, 자동 엔진(`tester="AI"`)과 사람이 입력한 결과가 같은 저장소에 공존하길 원한다. 그래야 출처를 구분하면서 단일 진실 소스를 유지한다.
16. QA 담당자로서, 재크롤하거나 테스트를 재실행해도 기존 URL별 결과가 보존되길 원한다. 그래야 누적된 점검 이력과 수동 보정이 사라지지 않는다.
17. QA 담당자로서, 특정 URL 하나만 즉시 단건 실행(run-one)하고 싶다. 그래야 전체 재실행 없이 한 페이지만 다시 점검한다.
18. QA 담당자로서, 키 없이 단건 결과만으로도 해당 페이지 status가 갱신되길 원한다. 그래야 키 유무와 무관하게 부분 점검이 가능하다.
19. QA 담당자로서, 시스템 정보(이름·환경 URL·옵션)를 수정하고 싶다. 그래야 변경된 환경에 맞게 점검을 유지한다.
20. QA 담당자로서, 시스템을 수정할 때 URL/렌더 옵션이 바뀐 환경과 신규 환경만 재크롤되길 원한다. 그래야 불필요한 전체 재크롤을 피한다.
21. QA 담당자로서, 수정 시 제거한 환경은 함께 삭제(cascade)되길 원한다. 그래야 더 이상 점검하지 않는 환경이 남지 않는다.
22. QA 담당자로서, 더 이상 필요 없는 시스템을 삭제하고 싶다. 그래야 목록을 깔끔하게 유지한다.
23. QA 담당자로서, 환경 이름/URL을 보고 PROD/DEV/ENV가 자동 판별되어 배지로 표시되길 원한다. 그래야 환경 종류를 즉시 구분한다.
24. QA 담당자로서, 크롤이 끝나기 전에 테스트를 실행하면 명확한 거부(409)를 받고 싶다. 그래야 잘못된 순서로 실행하지 않는다.
25. QA 담당자로서, 백그라운드 작업이 실패하면 예외로 끊기지 않고 해당 레코드 status가 `error`로 표시되고 메시지가 노출되길 원한다. 그래야 무엇이 잘못됐는지 화면에서 확인한다.
26. QA 담당자로서, 테스트 트리거 응답에서 현재 AI 사용 가능 여부(`ai_available`)를 알고 싶다. 그래야 이번 실행에 AI 평가가 포함되는지 미리 안다.
27. QA 담당자로서, 결과 화면의 상태가 일관된 배지 색(통과=초록, 실패=빨강, 차단/경고=앰버, 미점검/대기=회색, 진행중=펄스)으로 표시되길 원한다. 그래야 색만으로 빠르게 읽는다.
28. QA 담당자로서, 정적 크롤을 기본으로 빠르게 돌리고, 필요할 때만 JS 렌더 크롤(Playwright)을 옵션으로 켜고 싶다. 그래야 대부분의 경우 빠르게 점검하고 막히면 끄고 진행한다.
29. QA 담당자로서, mock 사이트만으로 전체 흐름을 시연하고 싶다. 그래야 민감정보/사내망 제약 없이 데모할 수 있다.
30. QA 담당자로서, 헬스 엔드포인트(`/api/health`)로 백엔드 생존을 확인하고 싶다. 그래야 데모 전 기동 상태를 점검한다.

## Implementation Decisions

**범위 축소 (가장 중요한 결정)**
- 이번 3주의 산출물은 **"크롤 → AI 페이지 평가 → 결과 확인" 단일 흐름**이다. 운영↔개발 AI 비교, 테스트케이스 자동생성, 이력/아키텍처/리포트 탭은 이번 범위 밖.
- "안 함" 기능의 코드는 **삭제하지 않고 라우팅/탭에서 숨김** 처리한다. 데모 경로에서 빼는 것으로 충분하며, 시간이 남으면 다시 켠다.

**백엔드 (FastAPI, `:10001`, `/docs`)**
- 모든 경로는 `/api` 프리픽스. 비동기 작업은 `BackgroundTasks`. 스키마는 `schemas.py` 기준.
- 모듈 역할: `crawler.py`(정적 BFS 크롤, same-site 판정, `build_tree`, `tldextract` 오프라인 스냅샷), `crawler_render.py`(Playwright 렌더 크롤 — 옵션, 데모 기본 아님), `ai_tester.py`(`collect_pages`/`health_check`/`evaluate_page`/`_parse_json`), `database.py`(engine/SessionLocal/Base/get_db), `main.py`(라우트 + `_migrate()` + 백그라운드 `run_crawl`/`run_crawls_concurrently`/`run_test`). `comparator.py`는 이번 범위 미사용.
- **백그라운드 작업 관례**: 새 `SessionLocal()`을 열고 `finally`에서 닫아 요청 세션과 분리한다. 실패는 예외를 던지지 않고 해당 레코드 `status="error"` + `error` 메시지로 기록·노출한다.

**API 계약 (핵심)**
- 시스템 CRUD: `GET/POST /api/systems`, `GET/PUT/DELETE /api/systems/{id}`. POST 직후 `run_crawls_concurrently`로 환경별 크롤 동시 실행. PUT은 URL/render 옵션이 바뀐 환경+신규 환경만 재크롤하고, `id` 빠진 환경은 cascade 삭제.
- 크롤: `POST /api/environments/{id}/crawl` → `202 {status:"scheduled"}`, `GET` → `CrawlDetail{status,page_count,error,crawled_at?,tree?}`. `render_js=true`면 렌더 크롤, 아니면 정적. **데모 기본은 정적 크롤.**
- 테스트(주인공): `POST /api/environments/{id}/test` → `202 {status:"scheduled", ai_available}` (크롤 미완료 시 **409**), `GET .../test` → `TestRunStatus`(진행률 폴링), `GET .../tests` → `TestResultsResponse{results:[TestResultOut]}`, `PUT .../tests` → 수동 덮어쓰기(`TestResultUpsert`), `POST .../tests/run-one` → 단건 즉시 실행(`RunOneRequest{url}`).
- `run_test` 절차: 크롤 트리에서 페이지 수집 → `health_check`(키 불필요) → 키 있으면 상위 `AI_PAGE_LIMIT`(기본 15) 페이지를 `evaluate_page`로 평가(동시성 Semaphore 4) → `TestResult` upsert. 건강성 status(ok/warn/fail)를 프론트 status(pass/blocked/fail)로 환산.
- 헬스: `GET /api/health` → `{status:"ok"}`. `/compare`·`/compare-run` 라우트는 남겨도 데모/프론트에서 호출하지 않는다.

**데이터 모델 (SQLite 단일 파일 `backend/test_support.db`, SQLAlchemy 2.0)**
- 관계: `System 1—N Environment`, `Environment 1—1 CrawlResult`, `Environment 1—1 TestRun`, `Environment 1—N TestResult`.
- TestResult가 `(environment_id, url)` 키로 보존되는 **단일 소스**이며 사이트맵·결과 화면이 모두 이를 읽는다. `CompareRun` 테이블은 남겨두되 사용하지 않는다.
- status enum: 크롤/테스트 진행 = `pending/running/done/error`(API 상태엔 `idle`/`scheduled` 추가), URL별 결과 = `pass/fail/blocked/untested`.
- TestResult.`tester`는 `"AI"` 또는 사람 이름. `detail_json`에 자동 점검 상세(http_status, load_ms, issues[], ai{}) 저장 — 내부 스키마는 코드에서 동적 구성(키 수준만 규정).
- **마이그레이션**: 정식 도구 없음. `main.py::_migrate()`가 누락 컬럼(`render_js`, `crawl_depth`, `max_pages`, TestRun 집계 컬럼 등)을 가볍게 `ALTER`.

**AI 동작 (`ai_tester.py`)**
- 키는 `backend/.env`의 `ANTHROPIC_API_KEY`, 모델 기본값 `claude-opus-4-8`(`ANTHROPIC_MODEL`로 변경).
- **Graceful degradation**: 키가 없어도 `health_check`는 항상 동작하고 `evaluate_page`만 비활성. `ai_available()`가 키 보유 여부를 알려주고 테스트 트리거 응답에 포함된다.
- Claude 응답은 `_parse_json`으로 코드펜스/잡텍스트를 벗겨 파싱.

**프론트엔드 (React + Vite, `:10000`)**
- 라우터 라이브러리 없음 — `App.jsx::parseRoute`가 `window.location.hash`를 파싱하는 해시 라우팅. 모든 백엔드 호출은 `src/api.js`의 `api` 객체로 집중(`/api` 상대경로 → Vite 프록시).
- **시스템 상세 탭 4종 유지**: overview, sitemap(NodeDetailPanel·수동 보정), results(주인공 화면, 상단 집계 요약 한 줄), settings. test-cases/compare/runs/reports 탭과 `#/history`·`#/reports`·`#/architecture` 라우트는 메뉴에서 숨김.
- 데모 동선: `#/systems/new` → `#/systems/{id}`(overview→sitemap→results).
- 디자인 시스템(NHQA 브랜드) 그대로 유지: `src/styles.css` 토큰 + `.design-sync` 프리미티브(`window.NHDS`: Badge, EnvironmentBadge, StatCard, StatusSummaryBanner, SummaryCards, EmptyState, NHLogo; 필터 SegmentedControl/FilterDropdown/SortHeader).
- 상태→배지 매핑: pass/done=초록, fail/error=빨강, blocked/warning=앰버, untested/pending=회색(펄스), running=초록(펄스).
- 환경 자동판별 `lib/qa.js::envKind`: 운영/prod/live/상용→PROD, 개발/dev/stag/qa/test/local→DEV, 그 외 ENV.
- lib 재사용: `lib/qa.js`(envKind, rateTone, aggregateTests, sumAggregates, flattenPages), `lib/result.js`, `lib/datetime.js`(KST), `lib/url.js`, `lib/settings.js`. `lib/testcases.js`는 미사용.

**포트 규약 (반드시 준수)**
- 10000~10010만 사용, `0.0.0.0` 바인딩. Frontend `:10000`(`/api`→`:10001` 프록시), Backend `:10001`(`/docs`), Mock 운영/개발 `:10002`/`:10003`.
- `mock-sites/serve.py`(stdlib ThreadingHTTPServer), `./run.sh`가 한 번에 기동. **README의 8000/5173 포트는 오류 — 10000/10001로 통일.**

## Testing Decisions

**좋은 테스트의 기준**
- 외부 동작(관찰 가능한 결과)만 검증하고 구현 세부에 결합하지 않는다. HTTP 요청에 대한 응답 상태/스키마/저장 상태를, AI 호출 같은 외부 의존성은 mock으로 대체해 검증한다.

**테스트 시접(seam) — 가능한 가장 높은 곳 하나를 우선**
- **1차 시접 = FastAPI HTTP API 경계(`/api/...`).** 거의 모든 동작(시스템 CRUD, 크롤 스케줄/상태, 테스트 트리거/진행률/결과, 수동 upsert, run-one, 409/202 등 상태 코드)이 이 한 시접에서 end-to-end로 검증된다. 백그라운드 작업은 동기적으로 호출하거나 완료까지 폴링해 결과를 단언한다. → `pytest`로 `backend`에서 실행(`python -m pytest -q`).
- **외부 경계는 mock으로 차단:** `evaluate_page`(Claude 호출)와 실제 네트워크 크롤은 mock/로컬 mock 사이트(`:10002`)로 대체해 결정적(deterministic)으로 만든다. 이로써 `ai_available` 분기(키 있음/없음)를 모두 테스트한다.
- **순수 함수는 별도 단위 시접(보조):** 프론트 `lib/qa.js`(envKind, aggregateTests, sumAggregates, flattenPages) 등 부수효과 없는 유틸은 입력→출력으로 직접 단위 테스트. status 환산(건강성 ok/warn/fail → pass/blocked/fail)과 status validator도 여기서 검증.
- *원칙: 시접은 적을수록 좋다. 새 시접을 만들기보다 HTTP API 시접 하나에 최대한 모은다.*

**테스트할 모듈**
- `main.py`의 라우트(통합), `ai_tester.py`의 `health_check`/status 환산 로직, `crawler.py`의 `build_tree`/same-site 판정/`normalize_url`, 프론트 `lib/qa.js` 유틸.

**Prior art**
- 기존 `backend` pytest 스위트(§10의 `python -m pytest -q`)가 동일한 HTTP 시접 패턴의 선례. 새 테스트도 이 패턴(FastAPI TestClient 기반 통합 + 외부 의존성 mock)을 따른다.

## Out of Scope

이번 3주엔 **안 함** (코드는 지우지 않고 숨김):
- 🚫 운영↔개발 AI 비교 전체 — `/compare`·`/compare-run`, `CompareRun` 모델, compare 탭, `comparator.py`. (가장 큰 덩어리이므로 통째로 제외 → "동기/비동기 경로 단일화" 미해결 질문도 자동 소멸.)
- 🚫 테스트케이스 자동 생성/분류 — test-cases 탭, `lib/testcases.js`.
- 🚫 이력 / 아키텍처 / 전역 리포트 탭 — 집계는 results 화면 상단 요약 한 줄로만.
- 🚫 인증 / 권한 / 멀티테넌시 (외부 오픈 바인딩 주의).
- 🚫 외부 CI / 이슈 트래커 연동 — 결과는 SQLite 단일 파일에만.
- 🚫 Alembic 등 정식 마이그레이션 — `_migrate()`의 수작업 ALTER가 전부.
- 🚫 Playwright 렌더 크롤은 데모 기본이 아닌 옵션 — 막히면 끄고 정적 크롤로 진행.

## Further Notes

**의존성 리스크 — 1일차에 닫을 점검표 (AI가 주인공이라 더 중요)**
- `ANTHROPIC_API_KEY` 발급/보유 → 없으면 건강성 점검만으로 데모(키는 발표 직전 확보 시도).
- 개발 PC에서 외부 API 호출 가능 여부(사내망 차단) → 차단이면 개인망/외부 환경에서 데모.
- 패키지/도구 설치 권한(FastAPI/SQLAlchemy/Playwright) → 없으면 정적 크롤만, Playwright 제외.
- 데이터 민감정보 여부 → 있으면 mock 사이트(`:10002`)로만 데모.
- 하나라도 막히면 데모는 안전망(건강성 점검)으로 전환한다.

**검증 방법 (요약)**
```bash
# 백엔드 테스트
cd backend && source .venv/bin/activate && python -m pytest -q

# 키 없이 전체 흐름 시연 (mock 사이트)
./run.sh        # 10000/10001/10002/10003 기동
#  → 시스템 등록(운영 :10002) → 크롤 done → 테스트(건강성만) → results 확인
#  → GET /api/health, /docs 확인
```
- 데모 합격선(7/15): Solution의 성공 기준 1~3이 끊김 없이 재생.
- AI 경로: `backend/.env`에 키 설정 시 results에 AI 코멘트 표시 확인.

**리스크**
- 범위(최대 리스크, 누적 ~50시간) → AI 평가 한 흐름에 집중하고 나머지는 숨김.
- AI 의존성(키/사내망/설치 권한) → 1일차 점검표로 닫고 막히면 건강성 안전망으로 전환.
- 막힘 단일 경로(Playwright·비동기)는 데모 기본에서 제외해 학습 곡선 리스크 완화.
- 외부 오픈 바인딩(`0.0.0.0` + 인증 없음) → 신뢰된 네트워크에서만.
- SQLite 단일 파일 → 동시 쓰기/규모 한계, 백업은 파일 복사.

**미해결 질문**
- ✅ README 포트 불일치 → 10000/10001로 통일.
- ✅ CompareRun vs compare → 비교 기능을 범위 밖으로 빼서 종결.
- ⬜ AI 키/사내망/설치 권한 → 1일차 점검표로 확정 필요(데모 가능 여부를 가르는 핵심).
- ⬜ 현재 구현이 어디까지 도는지 → 착수 시 성공 기준 1~3을 실제로 돌려 확인.
- ⬜ `detail_json` / `ai_summary_json` 내부 스키마는 코드에서 동적 구성(키 수준만 기재).
