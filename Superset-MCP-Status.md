# Apache Superset MCP 작업 현황과 이해 가이드

> 조사 기준: 2026년 11월 4일, 한국 시간
> 목적: 기여할 작업을 바로 고르기보다, Superset MCP가 무엇을 하고 어디로 발전하는지 이해하기 위한 개인 학습 문서
> 형식: 구현된 기능, 병합된 변경, 진행 중인 PR, 작성자의 해석을 구분한 스냅샷

## 1. 먼저 알아둘 핵심

Superset MCP는 AI가 Superset의 데이터셋·차트·대시보드를 발견하고, 데이터를 조회하며, 허용된 범위에서 차트와 대시보드를 만들거나 수정하게 해 주는 인터페이스다. LLM 자체를 Superset 안에서 실행하는 기능과는 별개의 서버다. 외부 AI 클라이언트가 이 서버를 호출할 수 있으며, Superset 내부 AI 기능도 이 도구들을 활용하는 방향으로 제안되어 있다. [MCP 서버 문서](https://github.com/apache/superset/blob/master/docs/admin_docs/configuration/mcp-server.mdx), [내장 AI 제안 PR #42805](https://github.com/apache/superset/pull/42805)

**현재 흐름을 다섯 가지로 읽으면 이해하기 쉽다.**

1. **사용자가 보는 숫자와 AI가 답하는 숫자를 일치시키기**: 대시보드 필터, 시간 범위, Jinja, 저장된 차트 설정을 조회 경로에 전달한다.
2. **업무 지표를 이해하고 조회하기**: SQL 테이블뿐 아니라 Semantic Layer의 지표·차원·호환성·식별자 버전을 다룬다.
3. **답을 차트로 보여 주기**: PNG 미리보기는 병합됐고, 채팅 안에서 조작하는 차트는 별도 개발 중이다.
4. **실제 운영에 견디게 하기**: 권한, 토큰 scope, 실행 시간 제한, 동시성, 쿼리 이력과 오류 분류를 다듬는다.
5. **AI 클라이언트가 도구를 제대로 선택하게 하기**: 도구 검색, 압축된 설명, 입력 스키마와 오류 메시지를 개선한다.

이 다섯 가지는 아래 PR들을 묶어 해석한 것이며, 프로젝트가 발표한 공식 로드맵이나 일정은 아니다.

### 조사 범위와 숫자

| 항목 | 확인 결과 | 해석할 때 주의할 점 |
|---|---:|---|
| 제목에 MCP가 포함된 열린 PR | 18개 | 관련 작업 전체가 아니다. 제목이 semantic-layer, SQL, AI인 작업은 빠질 수 있다. |
| 2026-10-01 이후 병합되고 제목에 MCP가 포함된 PR | 69개 | 조사일까지의 검색 결과다. 기능 69개라는 뜻은 아니며 수정·테스트·문서 PR도 포함한다. |
| 제목에 MCP가 포함된 열린 일반 이슈 | 5개 | 이슈가 열려 있어도 최신 master에서 동일하게 재현된다는 뜻은 아니다. |
| 조사 중 확인한 원격 master | `f013eac9005f659829027a8fcdf42050d8ec15aa` | 최신 개발 상태와 배포된 릴리스의 상태는 다르다. |

[열린 PR 검색](https://github.com/apache/superset/pulls?q=is%3Apr+is%3Aopen+mcp+in%3Atitle), [기간 내 병합 PR 검색](https://github.com/apache/superset/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-10-01+mcp+in%3Atitle), [열린 이슈 검색](https://github.com/apache/superset/issues?q=is%3Aissue+is%3Aopen+mcp+in%3Atitle), [기준 master](https://github.com/apache/superset/commit/f013eac9005f659829027a8fcdf42050d8ec15aa)

로컬 코드 확인에는 `5a70694c58a24d500d725f5fabf62561b42a00dc` 체크아웃도 사용했다. 따라서 로컬 파일에서 확인한 사실과 그 이후 병합된 변경을 구분했다. 예를 들어 필터 선택지 조회 #45357은 로컬 체크아웃 이후 병합된 변경이다. **이 문서의 “병합됨”은 개발 브랜치 반영을 뜻하며, 특정 배포 버전에서 사용할 수 있다는 보장은 아니다.**

## 2. MCP가 Superset에서 맡는 역할

### 2.1 요청이 지나가는 길

```mermaid
flowchart TD
    U["사용자: 이 대시보드의 유럽 매출을 설명해 줘"]
    A["외부 AI 클라이언트"]
    M["Superset MCP 서버 · FastMCP"]
    G["사용자 인증 · scope · 권한 · 요청 문맥"]
    T["도구: 데이터 발견 / 조회 / 차트와 대시보드 조작"]
    S["Superset의 DAO · Command · 쿼리 처리"]
    D[("메타데이터 DB: 차트·대시보드 정의")]
    W[("분석 DB 또는 Semantic Provider")]
    U --> A --> M --> G --> T --> S
    S --> D
    S --> W
    S --> R["데이터 · 오류 · 링크 · 미리보기"]
    R --> A
```

MCP 서비스는 Superset 웹 서버와 별도 프로세스로 실행하며, 설정과 메타데이터 저장소를 공유한다. FastMCP가 MCP 요청을 받고, Superset의 Flask 문맥과 기존 비즈니스 로직을 사용해 처리한다. 모든 도구가 REST API를 HTTP로 다시 호출하는 구조로 이해하면 부정확하다. [서버 문서](https://github.com/apache/superset/blob/master/docs/admin_docs/configuration/mcp-server.mdx), [공통 실행 코드](https://github.com/apache/superset/blob/master/superset/mcp_service/mcp_core.py)

도구를 볼 때는 네 부분을 함께 읽으면 좋다.

- **입력 스키마**: AI가 무엇을 전달할 수 있는지 정의한다.
- **도구 함수**: 입력을 받아 어떤 작업 경로를 선택하는지 보여 준다.
- **공통 처리·권한·문맥**: 여러 도구에 걸친 규칙을 적용한다.
- **기존 Superset 로직**: 실제 조회, 저장, 쿼리 실행을 담당한다.

### 2.2 자주 나오는 용어

| 용어 | 여기서 뜻하는 것 | 예 |
|---|---|---|
| Tool | AI가 호출할 수 있는 함수 | `get_chart_data`, `execute_sql` |
| Resource | URI로 읽는 자료 | 인스턴스·스키마 관련 리소스 |
| Prompt | 반복 작업을 안내하는 프롬프트 템플릿 | 분석·차트 생성 안내 |
| Schema | 입력·출력의 구조와 제약 | 필수 인자, 허용 필터, 반환 필드 |
| Metadata DB | Superset 자체 객체를 저장하는 DB | 차트 설정, 대시보드 배치, 쿼리 이력 |
| Warehouse / 분석 DB | 실제 분석 대상 데이터가 있는 DB | PostgreSQL, ClickHouse 등 |
| Semantic Layer | 업무 지표와 차원을 이름·규칙으로 제공하는 계층 | 매출 지표, 지역 차원, 조합 가능 여부 |
| QueryContext | 차트를 실행하기 위한 쿼리·설정 문맥 | 필터, 시간 범위, 데이터 소스 |
| Scope | 토큰이나 요청에 적용되는 범위 | 토큰의 읽기 권한, 대시보드 필터 문맥 |
| Permalink | 필터·탭 상태 등을 담은 공유 링크 | 필터 적용 후 반환하는 대시보드 링크 |

**토큰 scope와 대시보드 scope는 같은 개념이 아니다.** 전자는 토큰에 허용된 동작 범위이고, 후자는 어떤 대시보드·필터 상태로 분석해야 하는지에 관한 문맥이다. 데이터 접근 권한과 RLS는 별도로 지켜져야 한다. [인증과 대시보드 scope 문서](https://github.com/apache/superset/blob/master/docs/admin_docs/configuration/mcp-server.mdx)

## 3. 이미 구현된 기능을 업무 흐름으로 보기

아래는 개발 코드와 병합된 변경을 기준으로 한 대표 기능이다. 도구의 노출과 실행 가능 여부는 사용자 권한, 설정, 기능 플래그, 배포 버전에 따라 달라진다.

| 흐름 | 대표 도구 | 사용자가 얻는 것 |
|---|---|---|
| 무엇이 있는지 찾기 | `get_catalog`, `list_dashboards`, `list_datasets`, `list_charts`, `get_schema` | 자산 목록과 유효한 조회 방법 |
| 대시보드 이해 | `get_dashboard_info`, `get_dashboard_layout`, `get_dashboard_datasets` | 구성·차트·데이터 소스·필터 문맥 |
| 대시보드 분석 | `get_dashboard_data`, `get_chart_data` | 차트 또는 대시보드의 제한된 데이터 |
| 필터 조작 | `apply_dashboard_filters`, `manage_native_filters` | 필터 상태 적용 또는 저장된 필터 구성 변경 |
| 업무 지표 조회 | `list_metrics`, `get_table`, `get_compatible_dimensions`, `get_compatible_metrics` | 가능한 지표·차원 조합으로 데이터 조회 |
| SQL 사용 | `execute_sql` | SQL 실행과 결과 수신 |
| 차트 작성·수정 | `generate_chart`, `update_chart`, `get_chart_type_schema` | 지원 차트 타입의 설정·미리보기·저장 |
| 대시보드 작성·관리 | `generate_dashboard`, `update_dashboard`, `duplicate_dashboard` 등 | 차트 배치와 대시보드 수정 |
| 결과 표시 | `get_chart_preview` | 텍스트·테이블·Vega-Lite·링크·조건부 PNG 미리보기 |
| 확장 기능 | `@tool`, `@prompt` | 확장 개발자의 도구·프롬프트 등록 |

[도구 안내 코드](https://github.com/apache/superset/blob/master/superset/mcp_service/app.py), [확장 MCP 문서](https://github.com/apache/superset/blob/master/docs/developer_docs/extensions/mcp.md), [Semantic Layer 도구 PR #41611](https://github.com/apache/superset/pull/41611)

### 헷갈리기 쉬운 구분

**필터 적용과 필터 구성 변경**: `apply_dashboard_filters`는 기존 필터에 값을 적용하고 상태를 담은 링크를 돌려주는 흐름이다. `manage_native_filters`는 저장된 대시보드의 필터 구성을 편집한다. “유럽으로 필터링해 줘”와 “지역 필터를 하나 만들어 줘”는 서로 다른 작업이다. [필터 문서](https://github.com/apache/superset/blob/master/docs/developer_docs/extensions/mcp.md)

**차트 생성과 조회**: `generate_chart`는 지원되는 설정을 Superset 차트 설정으로 변환한다. `get_chart_data`는 기존 차트를 실행해 데이터를 가져온다. 프런트엔드가 만드는 쿼리와 Python 경로가 재구성하는 쿼리가 항상 완전히 같다고 가정하면 안 된다. 이 차이는 미리보기·Jinja·시간 범위 관련 작업을 이해하는 열쇠다. [MCP Apps PR의 한계 설명](https://github.com/apache/superset/pull/43483)

**원본 SQL 데이터셋과 외부 Semantic View**: 같은 “데이터 조회”라도 입력의 식별자, 가능한 지표·차원, 권한과 provider 규칙이 다르다. Semantic 도구는 두 종류의 소스를 다루지만, 모든 SQL 데이터셋 편집 도구가 Semantic View에도 적용되는 것은 아니다. [Semantic 도구 PR #41611](https://github.com/apache/superset/pull/41611), [구분을 명확히 한 PR #44994](https://github.com/apache/superset/pull/44994)

## 4. 최근 병합 작업이 보여 주는 방향

### 4.1 대시보드와 같은 문맥에서 답하기

사용자가 대시보드에서 “유럽, 올해”를 선택한 뒤 AI에게 질문했는데, AI가 전체 지역·전체 기간의 숫자를 답하면 쿼리 자체가 정상 실행되어도 답은 틀린다.

- **#44800 — 병합됨**: 대시보드 필터 scope를 데이터셋·SQL·차트 도구 호출에 적용하는 경로를 보강했다. 모델이 도구 인자를 잘못 주거나 재시도하더라도 문맥이 빠지지 않도록 하는 작업이다. [PR](https://github.com/apache/superset/pull/44800)
- **#44893 — 병합됨**: 숫자 범위와 시간 단위 필터를 만들고 적용하는 기능을 확장했다. [PR](https://github.com/apache/superset/pull/44893)
- **#45242 — 병합됨**: 존재하지 않는 select 필터 값을 적용하는 요청을 거절하도록 했다. [PR](https://github.com/apache/superset/pull/45242)
- **#45357 — 병합됨, 한국 시간 11월 3일**: `get_dashboard_info`에서 필터의 선택 가능한 값을 제한적으로 발견할 수 있게 했다. 예컨대 “유럽”이라는 말이 실제 저장값 중 무엇에 해당하는지 추측에 의존하지 않게 한다. [PR](https://github.com/apache/superset/pull/45357)

**읽을 관점**: 필터 정의, 필터 선택값, 드롭다운 선택지, 쿼리에 적용되는 조건은 서로 다르다. 어느 하나만 처리해도 끝나는 문제가 아니다.

### 4.2 Semantic Layer를 AI 분석의 기반으로 만들기

- **#41611 — 병합됨**: 지표 발견 → 호환 차원 확인 → 데이터 조회의 기본 도구 네 개를 도입했다. [PR](https://github.com/apache/superset/pull/41611)
- **#44393 — 병합됨**: 차트 도구에서 Semantic View를 대상으로 삼는 기능을 추가했다. [PR](https://github.com/apache/superset/pull/44393)
- **#45153 — 병합됨**: 알 수 없는 semantic 선택을 호환성 조회에서 거절하도록 했다. [PR](https://github.com/apache/superset/pull/45153)

여기서 어려운 점은 지표 이름이 존재하는지만 확인하는 것이 아니다. “매출”과 “상품”을 함께 조회할 수 있는지, 예전 식별자로 저장된 차트가 같은 대상을 뜻하는지까지 확인해야 한다. 이 문제가 아래의 버전·재선택 PR로 이어진다.

### 4.3 결과를 실제 차트로 보여 주기

- **#44558 — 병합됨, 한국 시간 10월 20일**: `get_chart_preview(format="png")`에 호출 사용자 문맥으로 렌더링한 PNG 미리보기를 추가했다. 저장된 차트를 대상으로 하며, guest·저장되지 않은 상태·추가 대시보드 필터 등에는 명시적 제약이 있다. [PR](https://github.com/apache/superset/pull/44558)
- **#44948 — 병합됨**: Big Number가 실제로 보여 주는 headline 값을 차트·대시보드 데이터에 추가했다. 샘플 행만 보고 AI가 대표 숫자를 잘못 추측하는 문제를 줄이는 방향이다. [PR](https://github.com/apache/superset/pull/44948)
- geographic, Bullet, Sunburst 등 차트 타입 지원도 확장됐다. [#44148](https://github.com/apache/superset/pull/44148), [#43770](https://github.com/apache/superset/pull/43770), [#43771](https://github.com/apache/superset/pull/43771)

**PNG와 MCP Apps는 다르다.** PNG는 렌더링된 정적 이미지다. MCP Apps PR은 채팅 안에서 클릭·드릴다운할 수 있는 위젯을 목표로 하며 아직 병합되지 않았다.

### 4.4 오래 걸리는 도구를 운영 가능한 서비스로 만들기

- **#44581 — 병합됨**: 느린 warehouse 작업이 MCP transport를 막지 않도록 worker 실행, 메타데이터 작업과의 동시성 분리, 실행 기한과 취소 처리를 보강했다. [PR](https://github.com/apache/superset/pull/44581)
- **#44604 — 병합됨**: `execute_sql`의 요청 limit이 SQL에 이미 있는 더 작은 LIMIT을 늘리지 않도록 했다. [PR](https://github.com/apache/superset/pull/44604)
- **#44949 — 병합됨**: SQL 결과를 응답의 여러 곳에 중복해서 담는 문제를 줄였다. [PR](https://github.com/apache/superset/pull/44949)
- **#44951 — 병합됨**: 대시보드 데이터셋의 컬럼 메타데이터 크기를 제한할 수 있게 했다. [PR](https://github.com/apache/superset/pull/44951)

성능은 단순히 “쿼리가 빠른가”만의 문제가 아니다. 한 요청이 다른 사용자를 막는지, 취소 후 자원이 정리되는지, 응답이 클라이언트 한도를 넘는지도 포함한다.

### 4.5 AI가 도구를 발견하고 실패를 복구하게 만들기

- **#45084 — 병합됨**: native 도구 목록을 선택적으로 압축하는 기능을 추가했다. [PR](https://github.com/apache/superset/pull/45084)
- **#44656 — 병합됨**: 도구 설명을 줄여도 호출에 필요한 제약은 보존하도록 했다. [PR](https://github.com/apache/superset/pull/44656)
- **#44682 — 병합됨**: BM25 도구 검색에서 정확한 도구 이름을 우선하도록 했다. [PR](https://github.com/apache/superset/pull/44682)
- **#44573 — 병합됨**: 부분 수정에서 생략과 null의 차이가 입력 스키마에 잘못 표현되어 값이 지워지는 문제를 다뤘다. [PR](https://github.com/apache/superset/pull/44573)

**읽을 관점**: 스키마와 설명은 부가 문서가 아니라 AI가 사용하는 인터페이스다. 서버 함수가 맞아도 AI가 잘못 호출하도록 유도하는 스키마라면 실제 사용은 실패할 수 있다.

## 5. 진행 중인 작업: 열린 PR 18개

아래 상태는 조사 시점 GitHub 메타데이터다. “열림”은 구현이 완성되었다거나 병합이 예정되었다는 뜻이 아니다. `requires:rebase`는 기준 브랜치와의 재정렬이 필요하다는 라벨이다. 각 PR의 성능 수치와 테스트 설명은 작성자 주장으로 보며, 이 문서에서 별도로 재실행하지 않았다.

### 5.1 분석 결과의 정확성과 추적성

| PR | 상태 | 해결하려는 문제 | 이해 포인트 |
|---|---|---|---|
| [#45993](https://github.com/apache/superset/pull/45993) SQL 실행 이력 | **Draft** | MCP 실행의 query_id·시각·실패·캐시 적중 이력이 SQL Lab과 어긋남 | 정상 실행 외에 취소·실패·캐시 경로도 사용자에게 설명 가능해야 한다. |
| [#43176](https://github.com/apache/superset/pull/43176) Jinja 문맥 일치 | 열림 | 조회·SQL 표시·컴파일·미리보기에서 필터·시간·URL 문맥이 달라짐 | 같은 차트라도 실행 경로가 여러 개다. |
| [#42841](https://github.com/apache/superset/pull/42841) x_axis 모호성 | 열림 | 컬럼 지정과 축 스타일이 같은 입력 이름을 사용 | AI 입력 계약과 프런트엔드 설정 이름의 충돌이다. |
| [#44351](https://github.com/apache/superset/pull/44351) SQL 조회 오류 구조화 | 열림 | SQLAlchemy 오류가 차트 오류 응답 계약으로 처리되지 않음 | AI가 재시도·수정을 할 수 있도록 오류 종류를 구분해야 한다. |
| [#45701](https://github.com/apache/superset/pull/45701) 없는 도구·리소스·프롬프트 | 열림 | 호출 실수가 내부 장애로 표시되고 오류 추적까지 전송됨 | “없음”과 “서버 고장”은 사용자·운영자 모두에게 다르게 보여야 한다. |

### 5.2 Semantic Layer 연동

| PR | 상태 | 해결하려는 문제 | 관계 |
|---|---|---|---|
| [#45905](https://github.com/apache/superset/pull/45905) 지표 발견 거절 전달 | **Draft · rebase 필요** | 접근 거절이 빈 목록·부분 성공처럼 보일 수 있음 | “데이터 없음”과 “접근 거절”을 구분한다. |
| [#45828](https://github.com/apache/superset/pull/45828) 새 차트의 selection version | 열림 | 새 MCP 차트가 현재 지표 식별자 버전을 전달하지 못함 | 현재 선택이라는 근거를 새 차트 쿼리에 전달한다. |
| [#45998](https://github.com/apache/superset/pull/45998) semantic table 전체 재선택 | **Draft** | 오래된 선택을 남긴 부분 수정에 최신 버전을 붙이면 잘못된 인증이 됨 | **#45828 위에 쌓인 PR**. 새 차트와 기존 차트 수정은 별도 문제다. |

**예시**: provider가 컬럼 식별 방식을 바꾸었을 때, 예전 `revenue`가 새 `O.REVENUE`와 같은 것인지 서버가 마음대로 추정하면 안 된다. 새 선택과 저장된 선택을 구분하는 작업이다. 실제 식별 방식은 provider마다 다르다. [#45828](https://github.com/apache/superset/pull/45828), [#45998](https://github.com/apache/superset/pull/45998)

### 5.3 인증·배포·확장 기반

| PR | 상태 | 작업 |
|---|---|---|
| [#45984](https://github.com/apache/superset/pull/45984) MCP_IGNORED_SCOPES | 열림 | IdP의 일반 scope와 Superset scope 검사 간 충돌을 조정하는 설정 제안 |
| [#45272](https://github.com/apache/superset/pull/45272) API key scope UI | 열림 | 사용자가 발급할 수 있는 scope만 제시하고 잘못된 요청을 명확한 400으로 응답 |
| [#43842](https://github.com/apache/superset/pull/43842) 비-MCP 프로세스 등록 생략 | 열림 | Celery 등 MCP를 제공하지 않는 프로세스가 host 도구를 불필요하게 import하는 비용 줄이기 |
| [#41607](https://github.com/apache/superset/pull/41607) 확장의 host 도구 교체 | 열림 · rebase 필요 | monkey patch 대신 `@tool(replaces=...)`로 기존 도구를 교체하는 확장 지점 제안 |

이 영역에서는 **인증된 사용자**, **사용자의 Superset 권한**, **토큰에 부여된 scope**, **대상 객체 접근**을 구분해서 읽어야 한다. scope를 조정하는 제안이 사용자 권한을 늘리는 기능인지는 별도로 확인해야 한다.

### 5.4 차트 작성과 대화형 표시

| PR | 상태 | 작업 |
|---|---|---|
| [#43567](https://github.com/apache/superset/pull/43567) Funnel | 열림 · rebase 필요 | 퍼널 차트 생성 플러그인 |
| [#43570](https://github.com/apache/superset/pull/43570) Heatmap | 열림 · rebase 필요 | 히트맵 차트 생성 플러그인 |
| [#43571](https://github.com/apache/superset/pull/43571) Radar | 열림 · rebase 필요 | 레이더 차트 생성 플러그인 |
| [#43573](https://github.com/apache/superset/pull/43573) Sankey | 열림 · rebase 필요 | 생키 차트 생성 플러그인 |
| [#43483](https://github.com/apache/superset/pull/43483) MCP Apps | **Draft · rebase 필요** | `render_chart`·재조회·대시보드 위젯으로 채팅 안에서 대화형 차트 표시 |

차트 타입 추가는 단순히 이름을 등록하는 작업이 아니다. 입력 스키마 → form_data 매핑 → 쿼리 생성 → 프런트엔드와 같은 집계·정렬 의미 → 미리보기의 연결이 필요하다. MCP Apps PR도 저장된 query_context가 없는 차트에서 Python 재구성 쿼리가 원래 화면과 달라질 수 있음을 한계로 명시한다. [#43567](https://github.com/apache/superset/pull/43567), [#43483](https://github.com/apache/superset/pull/43483)

### 5.5 Native AI의 외부 MCP 연동

| PR | 상태 | 작업 |
|---|---|---|
| [#45723](https://github.com/apache/superset/pull/45723) 외부 MCP client SDK 2 정렬 | **Draft · rebase 필요 · 본문에 ON HOLD 명시** | 아래 Native AI의 선택적 외부 MCP 클라이언트를 SDK 2 API에 맞추는 작업 |

위 표들은 합계 18개다. Native AI 본체와 그 밖의 semantic·SQL 작업은 이 숫자에 합산하지 않았다.

## 6. 함께 봐야 할 인접 프로젝트: Superset 내장 AI

**Superset MCP 서버와 Superset 내장 AI 어시스턴트는 구분해야 한다.**

| 구분 | MCP 서버 | Native AI 제안 |
|---|---|---|
| AI 대화 화면 | 외부 클라이언트가 제공할 수 있음 | Superset 내부 패널을 제안 |
| LLM 선택·대화 루프 | 클라이언트가 담당할 수 있음 | provider·agent runtime 계층을 제안 |
| Superset 작업 수행 | MCP 도구가 담당 | 기존 MCP 구현을 활용하는 방향 |
| 조사 시점 상태 | 이미 코드와 운영 문서 존재 | 본체 PR 열림, SIP hold 라벨 존재 |
| 쓰기 작업 | 도구와 권한에 따라 가능 | 기본 읽기 전용과 선택적 authoring을 분리하는 제안 |

- **[SIP-224 / #42806](https://github.com/apache/superset/issues/42806)**: 대시보드·차트·SQL Lab 문맥을 아는 내장 AI 어시스턴트 제안.
- **[본체 PR #42805](https://github.com/apache/superset/pull/42805)**: `AI_ASSISTANT` 기능 플래그, provider 교체 지점, 도구 실행 루프, 스트리밍·대화 저장 등을 제안. 조사 시점 open이며 `hold:sip!` 라벨이 있다.
- **[작성 기능 PR #43133](https://github.com/apache/superset/pull/43133)**: 차트·대시보드 작성 도구를 선택적으로 사용하는 제안. Draft이고 `hold:sip!` 라벨이 있다.
- **[#45723](https://github.com/apache/superset/pull/45723)**: 외부 MCP 클라이언트 SDK 연동. 본체와 SIP에 의존한다고 명시한다.

따라서 “Superset은 이미 내장 AI로 차트를 만들어 준다”라고 이 PR들을 현재 배포 기능처럼 설명하면 안 된다. 반대로 MCP 서버 개발이 내장 AI PR 병합을 기다리고 있다고 이해해도 안 된다. 두 흐름은 연결되지만 개발·출시 상태가 다르다.

## 7. 오래된 이슈를 읽을 때 생기는 함정

| 열린 이슈 | 제보 내용 | 이 문서에서의 판단 |
|---|---|---|
| [#41114 / SIP-215](https://github.com/apache/superset/issues/41114) | 실제 차트 이미지와 더 풍부한 구조화 정보 요청 | 이미지 부분은 #44558로 이미 병합됐다. 이슈 전체가 미구현이라고 보면 안 된다. |
| [#40917](https://github.com/apache/superset/issues/40917) | Custom SQL metric, saved metric, computed column 표현 부족 | 로컬 최신 계열 `ColumnRef`에는 `sql_expression`과 `saved_metric`이 존재한다. 요청 전체를 그대로 신규 기능으로 잡기 전에 하위 요구별 재확인이 필요하다. |
| [#43174](https://github.com/apache/superset/issues/43174) | Jinja 문맥의 조회·컴파일·미리보기 일관성 | #43176이 진행 중이므로 중복 구현을 피해야 한다. |
| [#40570](https://github.com/apache/superset/issues/40570) | Jinja virtual dataset의 차트 생성 실패 | 예전 6.1.0rc1 제보다. 최신 master 재현과 관련 PR 확인이 먼저다. |
| [#40423](https://github.com/apache/superset/issues/40423) | 인증·세션과 DetachedInstanceError | 이슈 토론에서 제보자가 fork에서 수정 시도 중이라고 밝혔다. 비어 있는 작업이라고 볼 수 없다. |

[ColumnRef 소스](https://github.com/apache/superset/blob/5a70694c58a24d500d725f5fabf62561b42a00dc/superset/mcp_service/chart/schemas.py), [#40423의 제보자 설명](https://github.com/apache/superset/issues/40423#issuecomment-4594858589)

**배운 점**: TODO, 열린 이슈, 기능 이름 하나만 보고 기여거리를 정하면 이미 구현된 기능이나 진행 중인 작업을 다시 만들기 쉽다. “누락되어 보인다”보다 “최신 코드에서 실제 사용자 흐름이 실패한다”가 더 좋은 출발점이다.

## 8. 무엇이 특히 활발한가 — 작성자의 해석

### 우선 살펴볼 세 축

**1순위: 대시보드 문맥을 보존하는 분석**

사용자가 보는 화면과 AI 답변의 일치 여부를 바로 확인할 수 있다. 필터·시간·탭·Jinja·저장된 QueryContext가 만나기 때문에 한 도구만 읽어서는 전체 동작을 이해하기 어렵다. #44800 → #45357 → #43176 순서로 읽으면 문맥 전달, 선택지 발견, 경로 간 일관성의 관계가 보인다.

**2순위: Semantic Layer와 차트 작성의 연결**

지표 조회를 넘어 실제 차트를 만들고 다시 수정하는 과정에서 버전·호환성·저장 상태 문제가 드러나고 있다. #41611 → #44393 → #45828 → #45998 순서가 좋다. 일반 SQL 데이터셋과 외부 provider의 차이를 이해하려면 이 축이 중요하다.

**3순위: 채팅에서의 시각화**

PNG는 실제로 병합된 단계이고, 대화형 위젯은 Draft 단계다. #44558과 #43483을 비교하면 “데이터를 얻는다”, “이미지를 본다”, “차트를 조작한다”의 차이를 이해할 수 있다. 사용자 경험은 눈에 잘 보이지만 클라이언트 지원과 쿼리 충실도까지 얽힌다.

### 함께 따라가야 할 기반 작업

실행 이력 #45993, worker/deadline #44581, import 비용 #43842, 도구 검색·스키마 작업은 위 기능들이 운영에서 쓸 만하게 만드는 기반이다. 새 차트 타입만이 의미 있는 기여인 것은 아니다. **사용자가 질문한 문맥을 유지하고, 실제 실행과 답변의 근거를 설명할 수 있게 하는 수정**도 중요한 흐름이다.

이는 확인한 PR 주제와 의존관계에 근거한 학습 우선순위다. 병합 일정, 유지보수자의 우선순위 또는 해당 영역에 미할당 작업이 남아 있다는 보장은 아니다.

## 9. 코드를 읽는 지도

| 알고 싶은 것 | 시작 경로 |
|---|---|
| 서버 초기화·도구 노출·검색 모드 | `superset/mcp_service/server.py`, `app.py` |
| 공통 list/info/schema 처리 | `superset/mcp_service/mcp_core.py` |
| 인증·토큰·권한 문맥 | `auth.py`, `jwt_verifier.py`, `composite_token_verifier.py`, `guest_scope.py` |
| 대시보드 필터 scope | `dashboard_scope.py`, `dashboard_scope_sql.py`, `dashboard/tool/apply_dashboard_filters.py` |
| 차트 입력과 타입 매핑 | `chart/schemas.py`, `chart/plugin.py`, `chart/plugins/` |
| 차트 조회·미리보기 | `chart/tool/get_chart_data.py`, `get_chart_preview.py`, `chart/query_result.py` |
| Semantic Layer 도구 | `semantic_layer/tool/`, `semantic_layer/schemas.py` |
| 실행 worker·캐시·응답 크기 | `worker.py`, `caching.py`, `utils/response_size_utils.py` |
| 확장 도구 등록 | `superset-core/src/superset_core/mcp/decorators.py`, `superset/core/mcp/core_mcp_injection.py` |
| 회귀 테스트 | `tests/unit_tests/mcp_service/` |

경로는 저장소 루트 기준이다. [MCP 소스 디렉터리](https://github.com/apache/superset/tree/master/superset/mcp_service), [테스트 디렉터리](https://github.com/apache/superset/tree/master/tests/unit_tests/mcp_service)

보안 관련 동작을 읽기 전에는 [SECURITY.md](https://github.com/apache/superset/blob/master/SECURITY.md)의 역할·능력 표를 확인한다. 도구가 SQL을 실행하거나 객체를 수정할 수 있다는 사실만으로 취약점이 되는 것은 아니다. 사용자의 허용 범위를 넘어서는지가 기준이다.

### 추천하는 첫 읽기 순서

1. **서버 관리자 문서**에서 배포·인증·도구 노출 방식을 훑는다.
2. **app.py의 도구 설명**에서 사용자 흐름을 파악한다.
3. **#44800 또는 #41611 중 하나**를 골라 문제와 설계를 읽는다.
4. 그 PR의 **입력 스키마 → 도구 → 공통 실행 경로 → 테스트**를 연결해서 읽는다.
5. 마지막에 후속 PR을 읽어 어떤 예외·운영 문제가 생겼는지 확인한다.

처음부터 전체 MCP 소스나 수십 개 PR을 순서대로 읽을 필요는 없다.

## 10. 이해를 확인하는 작은 실습

아래는 학습용 흐름이며, 이 문서 작성 중 실제 서비스에서 실행한 결과는 아니다.

### 실습 A — “지역별 매출을 알려 줘”

`list_metrics`로 매출 지표와 소스를 찾는다 → 호환 차원을 확인한다 → `get_table`로 조회한다.

확인할 것: 같은 이름의 지표가 여러 소스에 있으면 무엇으로 구분하는가? 호환되지 않는 차원은 어디서 거절되는가? 권한 거절과 결과 0행은 어떻게 다른가?

### 실습 B — “지금 이 대시보드에서 보이는 매출을 설명해 줘”

대시보드 정보와 상태를 읽는다 → 필터 문맥을 유지한 채 차트·대시보드 데이터를 조회한다 → 답변의 데이터 소스와 적용 필터를 확인한다.

확인할 것: 필터를 생략한 임의 SQL과 화면 숫자가 달라지는가? permalink 상태와 저장된 기본 필터는 같은가?

### 실습 C — “차트를 보여 줘”

같은 저장된 차트에 데이터 조회와 PNG 미리보기를 요청한다.

확인할 것: 행 데이터, Big Number headline, 정적 이미지가 각각 무엇을 제공하는가? 필터를 바꾼 상태의 PNG에는 어떤 제약이 있는가? MCP Apps가 병합되면 무엇이 추가되는가?

## 11. 다음에 기여 주제를 고를 때의 기준

학습 후에는 아래 순서로 후보를 좁히는 편이 좋다.

1. **사용자 상황을 한 문장으로 설명한다.** “어떤 질문·조작에서 무엇이 잘못되는가?”
2. **최신 master에서 재현한다.** 배포 버전 제보와 개발 브랜치 상태를 구분한다.
3. **관련 PR의 diff와 댓글을 읽는다.** 같은 파일을 고치는지보다 같은 동작을 해결하는지가 중요하다.
4. **수정 전 실패와 수정 후 성공을 보여 준다.** 재현 명령·응답·화면 중 하나로 차이를 드러낸다.
5. **권한·문맥·캐시·오류 경로를 확인한다.** 정상 호출 하나만 성공한다고 전체 작업이 끝난 것은 아니다.

이번에는 즉시 특정 이슈를 맡기보다, **대시보드 문맥 또는 Semantic Layer 중 한 축을 실제 호출로 이해한 뒤** 문제를 찾는 것이 적절하다.

## 12. 자료의 신뢰 범위와 갱신 방법

- 검색과 상태 조회는 GitHub의 이슈·PR 검색 API 및 각 PR의 상세 메타데이터를 사용했다.
- 주요 PR은 제목뿐 아니라 본문의 목적·제약·의존관계도 확인했다.
- PR 본문의 테스트·성능 설명을 독립적으로 검증한 보고서는 아니다.
- 열린 PR에는 설계 변경, 반려, 분리 또는 병합 가능성이 모두 있다.
- 일부 로컬 README·아키텍처 설명은 오래된 예제를 포함할 수 있다. 세부 운영 계약은 관리자 문서, 실제 코드, 관련 최신 PR을 교차 확인한다.
- 이 문서는 개인 학습 자료이며 Apache의 공식 현황 문서가 아니다.

갱신할 때는 1절의 검색을 다시 실행하고, 특히 **#43483, #42805, #45828, #45998, #45993**의 상태와 후속 PR부터 확인하면 전체 방향을 빠르게 따라갈 수 있다.

### 기본 참고 문서

- [MCP 서버 배포·인증·운영](https://github.com/apache/superset/blob/master/docs/admin_docs/configuration/mcp-server.mdx)
- [확장 개발자의 MCP 통합](https://github.com/apache/superset/blob/master/docs/developer_docs/extensions/mcp.md)
- [MCP 서비스 소스](https://github.com/apache/superset/tree/master/superset/mcp_service)
- [Superset 보안 모델](https://github.com/apache/superset/blob/master/SECURITY.md)
- [SIP-215: 미리보기 제안](https://github.com/apache/superset/issues/41114)
- [SIP-224: 내장 AI 제안](https://github.com/apache/superset/issues/42806)
