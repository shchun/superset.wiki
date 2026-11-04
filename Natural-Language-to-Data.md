# 자연어 질문 하나는 어떻게 데이터 조회와 답변이 되는가?

> 작성일: 2026년 11월 4일
>
> 대상: Superset MCP를 처음 이해하는 개발자
>
> **이 문서의 데이터, 프로젝트명, ID와 응답은 학습용 예시다. 실제 BigQuery나 Superset MCP를 호출해 얻은 실행 기록이 아니다.** 도구 이름·입력 필드·서버 처리 경로는 조사 시점 소스와 대조했다.

[Wiki Home](https://github.com/shchun/superset/wiki) · [Superset MCP 작업 현황](https://github.com/shchun/superset/wiki/Superset-MCP-Status)

## 1. 질문부터 정해 보자

사용자가 AI에게 다음과 같이 말한다.

> **“2026년 10월 지역별 순매출 상위 3곳을 알려줘.”**

사람에게는 간단한 문장이지만, 데이터를 조회하려면 다음 정보가 필요하다.

| 문장의 일부 | 조회에 필요한 구체적 의미 | 이 예시의 가정 |
|---|---|---|
| 순매출 | 사용할 지표와 계산 정의 | 저장된 지표 `net_revenue` |
| 지역별 | 묶어서 집계할 컬럼 | `region` |
| 2026년 10월 | 어떤 날짜 컬럼의 어떤 범위인지 | `sales_date`, 10월 1일 이상·11월 1일 미만 |
| 상위 3곳 | 정렬 기준과 반환 행 수 | 순매출 내림차순, 3행 |
| 말하지 않은 부분 | 데이터 소스·통화·접근 범위 | `sales_daily` 데이터셋, KRW, 호출 사용자에게 허용된 범위 |

“순매출”의 정의가 두 개이거나 여러 데이터 소스에 같은 이름이 있으면 AI가 하나를 임의로 골라서는 안 된다. 지표 설명을 확인하거나 사용자에게 선택을 요청해야 한다. 이 문서는 **조건이 확인된 뒤 진행하는 하나의 성공 경로**를 따라간다.

### 실습 환경을 가정하면

- Superset에 BigQuery 연결이 등록되어 있다.
- BigQuery 테이블 `demo-project.analytics.sales_daily`를 Superset의 SQL 데이터셋으로 등록했다.
- 그 데이터셋의 Superset ID가 `42`라고 가정한다.
- 저장된 지표 `net_revenue`의 정의는 `SUM(net_sales_amount)`다.
- `net_sales_amount`는 반품을 반영한 원화 순매출이며, 서로 다른 통화를 섞지 않는다.
- `sales_date`는 한국 영업일 기준으로 미리 정리된 날짜 컬럼이며 Superset에서 시간 컬럼으로 설정되어 있다.
- 외부 AI 클라이언트가 Superset MCP에 연결되어 있고, 호출 사용자가 메타데이터와 데이터 조회에 필요한 권한을 가진다.

여기서 **Superset의 “데이터셋 ID 42”**와 **BigQuery의 “analytics 데이터셋”**은 서로 다르다. Superset 데이터셋은 특정 테이블이나 SQL을 분석용 객체로 등록한 것이다. BigQuery 데이터셋은 테이블들을 담는 이름 공간이다.

[Superset BigQuery 연결 문서](https://superset.apache.org/user-docs/databases/supported/google-bigquery/)

## 2. 전체 그림: AI와 MCP 서버는 서로 다른 역할이다

```mermaid
flowchart TD
    U["사용자: 10월 지역별 순매출 상위 3곳"]
    A["AI 클라이언트와 모델<br/>질문 해석 · 도구 선택 · 결과 설명"]
    M["Superset MCP 서버<br/>도구 제공 · 입력 검증 · 사용자 문맥"]
    META[("Superset 메타데이터 DB<br/>데이터셋 · 저장 지표 · 컬럼 정의")]
    Q["Superset 공통 쿼리 경로<br/>접근 검증 · 쿼리 구성 · 캐시"]
    B[("BigQuery<br/>분석 대상 데이터")]
    R["구조화된 결과<br/>지역 · 순매출 · 기간 · 소스"]
    U --> A
    A -->|"발견 도구 호출"| M
    M --> META
    A -->|"조회 도구 호출"| M
    M --> Q
    Q -->|"캐시 미적중 시 실행"| B
    B --> Q
    Q --> R
    R --> A
    A -->|"출처와 조건을 포함한 답변"| U
```

**MCP 자체가 자연어를 SQL로 번역하는 모델은 아니다.** MCP는 클라이언트와 서버가 도구의 목록·입력·결과를 주고받는 규약이다. 이 예시에서는 AI 클라이언트가 질문을 도구 인자로 바꾸고, Superset이 저장된 지표와 데이터셋 정의를 사용해 쿼리를 구성한다.

외부 클라이언트의 구체적인 모델 호출 방식과 대화 루프는 클라이언트마다 다르다. 아래 그림은 공개적으로 관찰 가능한 요청·응답의 흐름을 설명하며, 모델의 내부 사고 과정을 재현하는 것이 아니다.

[서버 초기화와 도구 노출 코드](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/server.py), [get_table 구현](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_table.py)

## 3. 한 문장이 여러 번의 도구 호출이 되는 이유

아래는 이해를 위한 한 가지 호출 순서다. 매 질문마다 반드시 같은 순서나 같은 횟수로 실행되는 것은 아니다. 이미 확인한 메타데이터가 대화에 있으면 일부 발견 단계를 줄일 수 있다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant A as AI 클라이언트
    participant M as Superset MCP
    participant D as 메타데이터 DB
    participant B as BigQuery
    U->>A: 2026년 10월 지역별 순매출 상위 3곳
    A->>M: list_metrics로 순매출 후보 검색
    M->>D: 접근 가능한 데이터셋과 저장 지표 확인
    D-->>M: 지표명 · 정의 · 소스 ID
    M-->>A: net_revenue와 dataset_id 42
    A->>M: get_compatible_dimensions
    M->>D: 지표와 컬럼 메타데이터 확인
    M-->>A: region 등 사용 가능한 차원
    A->>M: get_table로 기간 · 집계 · 정렬 · 행 수 전달
    M->>M: 입력 · 대상 · 권한 검증과 쿼리 구성
    alt 쿼리 결과 캐시 미적중
        M->>B: 생성된 쿼리 실행
        B-->>M: 집계 결과
    else 유효한 쿼리 결과 캐시 적중
        M->>M: 캐시된 결과 사용
    end
    M-->>A: 데이터 · 기간 경계 · 소스 · 캐시 상태
    A-->>U: 결과를 표와 자연어로 설명
```

서버는 권한 검사와 요청 처리를 호출마다 적용한다. “앞에서 목록을 볼 수 있었으니 나중 조회도 무조건 허용된다”는 뜻은 아니다.

### 먼저 도구를 어떻게 알게 될까?

클라이언트가 MCP 서버에 연결하면 초기화와 도구 목록 조회를 통해 사용 가능한 인터페이스를 알아낸다.

Superset에는 도구를 직접 노출하는 모드와, 검색 후 호출하는 모드가 있다. 조사한 코드의 기본 tool-search 설정은 활성화되어 있으며, 일반적으로 `search_tools`와 `call_tool`, 별도로 항상 노출되는 도구들을 통해 목표 도구에 접근한다. 이름은 설정으로 바뀔 수 있다.

따라서 이 문서의 `list_metrics` 등의 이름은 **실제로 수행할 목표 도구**를 뜻한다. 검색 모드에서는 클라이언트가 먼저 검색하고 프록시를 통해 호출할 수 있다. 아래 JSON은 목표 도구의 인자이며, raw JSON-RPC 요청 전체나 검색 프록시의 입력 전체는 아니다.

[검색 모드 설정](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/mcp_config.py), [서버의 검색 transform 적용](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/server.py)

## 4. 1단계 — “순매출”이 무엇인지 찾는다

AI는 `list_metrics`를 사용해 저장된 지표의 이름·설명·데이터 소스를 확인할 수 있다.

**목표 도구: `list_metrics` / 입력 예시**

```json
{
  "request": {
    "search": "순매출",
    "page": 1,
    "page_size": 5
  }
}
```

**학습용 응답 일부**

```json
{
  "metrics": [
    {
      "name": "net_revenue",
      "description": "반품을 반영한 순매출 합계, KRW",
      "expression": "SUM(net_sales_amount)",
      "source": "builtin",
      "dataset_id": 42,
      "dataset_name": "sales_daily"
    }
  ],
  "success": true
}
```

응답은 설명에 필요한 필드만 발췌한 예시다. 실제 응답에는 페이지 정보와 다른 메타데이터도 포함된다.

여기서 중요한 결과는 **지표 이름 하나를 찾았다는 사실보다, 어떤 데이터 소스의 어떤 지표인지 확인했다는 점**이다. 다른 데이터셋의 `net_revenue`와 섞으면 정의나 집계 단위가 달라질 수 있다. 여러 페이지가 있으면 첫 페이지 결과만으로 “이 지표 하나뿐”이라고 단정하지 않는다.

이 예시의 `source: "builtin"`은 Superset의 등록 SQL 데이터셋이라는 뜻이다. 데이터가 Superset 메타데이터 DB 안에 저장되어 있다는 뜻은 아니다. 실제 데이터는 여전히 BigQuery에 있다.

[지표 발견 구현](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/list_metrics.py), [입출력 스키마](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/schemas.py)

## 5. 2단계 — “지역별” 집계가 가능한지 확인한다

선택한 지표에 `region` 차원을 사용할 수 있는지 `get_compatible_dimensions`로 확인한다.

**목표 도구: `get_compatible_dimensions` / 입력 예시**

```json
{
  "request": {
    "dataset_id": 42,
    "selected_metrics": ["net_revenue"],
    "selected_dimensions": []
  }
}
```

**학습용 응답 일부**

```json
{
  "compatible_dimensions": [
    {
      "name": "region",
      "description": "영업 지역",
      "groupby": true
    }
  ],
  "source": "builtin",
  "success": true
}
```

실제 응답에는 `region` 외의 컬럼도 있을 수 있다.

- **등록 SQL 데이터셋**에서는 유효한 선택 이름을 검증한 뒤 groupby 가능한 컬럼을 반환한다.
- **외부 Semantic View**에서는 provider가 지표·차원 사이의 호환성 규칙을 적용할 수 있다.

따라서 이 예시의 성공을 보고 “모든 지표는 모든 차원과 항상 함께 조회할 수 있다”라고 일반화하면 안 된다. 시간 컬럼 `sales_date`의 설정도 데이터셋 메타데이터에서 별도로 확인되어 있어야 한다.

[호환 차원 조회 구현](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_compatible_dimensions.py)

## 6. 3단계 — 질문을 명시적인 조회 요청으로 만든다

이제 확인한 식별자로 `get_table`을 호출한다.

**목표 도구: `get_table` / 입력 예시**

```json
{
  "request": {
    "dataset_id": 42,
    "metrics": ["net_revenue"],
    "dimensions": ["region"],
    "time_column": "sales_date",
    "time_range": "2026-10-01 : 2026-11-01",
    "order_by": ["net_revenue"],
    "order_desc": true,
    "row_limit": 3,
    "use_cache": true
  }
}
```

| 인자 | 질문과의 관계 |
|---|---|
| `dataset_id` | 발견 응답에서 확인한 데이터 소스 |
| `metrics` | “순매출” |
| `dimensions` | “지역별” |
| `time_column` | 어떤 날짜를 기준으로 10월을 판단할지 |
| `time_range` | 10월 1일 이상, 11월 1일 미만의 의도 |
| `order_by`, `order_desc` | 순매출이 큰 순서 |
| `row_limit` | 상위 3개 집계 행 |
| `use_cache` | 사용할 수 있는 쿼리 결과 캐시를 허용 |

**이 경로에서는 모델이 SQL 문장을 직접 작성해서 보내지 않는다.** 저장된 지표 이름과 차원 이름, 기간, 정렬 조건을 보낸다. Superset이 이를 기존 쿼리 처리 경로에 연결한다.

동점이 있으면 “상위 3개 행”과 “공동 순위를 모두 포함한 상위 3위”는 다를 수 있다. 이 예시는 전자다. 공동 순위를 원하면 별도의 조회·정렬 정책을 정해야 한다.

[GetTableRequest와 시간 경계 설명](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/schemas.py)

## 7. 4단계 — Superset이 검증하고 쿼리를 실행한다

`get_table`의 실제 코드 흐름을 단순화하면 다음과 같다.

```mermaid
flowchart TD
    I["get_table 요청"]
    V["입력 스키마와 호출 사용자 검증"]
    S["dataset_id로 데이터셋과 지표 정의 해석"]
    N["지표 · 차원 · 시간 컬럼 이름 검증"]
    Q["쿼리 구성 · QueryContext 생성"]
    P["ChartDataCommand.validate<br/>대상 데이터 접근 검증"]
    C{"쿼리 결과 캐시 적중?"}
    H["캐시된 결과"]
    B["BigQuery 쿼리 실행"]
    O["응답 형식 · 행 수 · 소스 · 기간 경계 정리"]
    I --> V --> S --> N --> Q --> P --> C
    C -->|"예"| H --> O
    C -->|"아니오"| B --> O
```

이 그림은 등록 SQL 데이터셋을 조회하는 정상 경로의 핵심 단계다. 바깥쪽 인증·scope·미들웨어·worker와 예외 경로는 생략했으며, 모든 내부 함수의 실행 순서를 그대로 그린 상세 호출 그래프는 아니다.

코드상으로는 `get_table`에서 요청을 해석하고, `execute_tabular_query`가 `QueryContextFactory`와 `ChartDataCommand`를 사용한다. 공통 경로의 `command.validate()`가 데이터 접근 검증을 수행한 뒤 실행 결과를 얻는다.

[도구 실행 경로](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_table.py), [공통 테이블 조회 경로](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/common/tabular_query.py)

### BigQuery에는 어떤 쿼리가 갈까?

**집계 의미를 설명하기 위한 등가 SQL 예시**는 다음과 같다.

```sql
SELECT
  region,
  SUM(net_sales_amount) AS net_revenue
FROM `demo-project.analytics.sales_daily`
WHERE sales_date >= DATE '2026-10-01'
  AND sales_date < DATE '2026-11-01'
GROUP BY region
ORDER BY net_revenue DESC
LIMIT 3;
```

이 SQL은 실제로 캡처한 생성 SQL이 아니다. 실제 문장은 dialect, 가상 데이터셋 SQL, RLS, 시간 처리와 추가 조건에 따라 달라진다. **10월 조건으로 필터링한 뒤 지역별로 집계하고, 집계 결과를 정렬해 3행을 선택한다**는 의미를 보여 주는 예시다.

Superset이 가진 데이터 접근 권한과 BigQuery 연결 자격 증명의 권한은 서로 다른 층이다. 한쪽이 허용하더라도 다른 쪽에서 거절될 수 있다.

### 캐시 적중이면 BigQuery를 호출하지 않을 수도 있다

MCP 응답 캐시와 Superset 쿼리 결과 캐시는 구분해야 한다. 위 그림은 공통 쿼리 경로의 결과 캐시만 보여 준다. MCP 응답 캐시의 활성화 여부와 TTL은 별도 설정이다.

`use_cache: true`는 항상 캐시를 사용한다는 뜻이 아니다. 사용 가능한 캐시가 있을 때 허용한다는 뜻이다. `force_refresh`나 `use_cache: false`의 쿼리 캐시 제어를 읽을 때도 바깥쪽 MCP 응답 캐시 설정은 별도로 확인해야 한다.

[캐시 상태 추출 코드](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/utils/cache_utils.py), [MCP 캐시 설정](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/mcp_config.py)

## 8. 5단계 — 서버는 문장이 아니라 근거가 되는 결과를 돌려준다

**학습용 get_table 응답 일부**

```json
{
  "success": true,
  "source": "builtin",
  "dataset_id": 42,
  "dataset_name": "sales_daily",
  "from_dttm": "2026-10-01T00:00:00",
  "to_dttm": "2026-11-01T00:00:00",
  "data": [
    {"region": "Asia", "net_revenue": 120000000},
    {"region": "Europe", "net_revenue": 90000000},
    {"region": "North America", "net_revenue": 60000000}
  ],
  "row_count": 3,
  "cache_status": {
    "cache_hit": false,
    "cache_type": "none",
    "cache_age_seconds": null,
    "refreshed": false
  },
  "warnings": []
}
```

이것도 전체 wire 응답이 아니라 설명용 필드 발췌다. 실제로는 컬럼 메타데이터, 요약, 성능 정보 등이 붙을 수 있고, 클라이언트 호환 설정에 따라 텍스트와 structured content의 전달 형태가 달라질 수 있다.

AI는 숫자 외에도 다음을 읽어야 한다.

- **소스**: 질문에서 의도한 데이터셋 42가 맞는가?
- **기간**: 반환된 시작·끝 경계가 요청한 10월에 해당하는가?
- **캐시**: 새 실행 결과인가, 이전 결과를 재사용했는가?
- **경고**: 조건 누락이나 제약을 답변에 반영해야 하는가?
- **행 수**: 전체 지역 수가 아니라 반환된 집계 행 수 아닌가?

`from_dttm`은 inclusive, `to_dttm`은 exclusive 경계다. 예시의 시간 문자열에는 UTC offset이 없다. 실제 응답의 naive 시각을 무조건 UTC나 KST라고 해석하지 말고 Superset의 논리적 시간 좌표와 데이터 소스의 시간 처리 설정을 확인한다. 이 예시에서는 한국 영업일 `DATE` 컬럼이라는 가정을 이미 명시했다.

상대 기간을 쓰는 경우에는 질문 시점과 캐시 생성 시점의 기간이 다를 수도 있다. 반환 경계와 캐시 상태를 함께 읽고, “방금 BigQuery에서 조회했다”라고 단정하지 않는다.

[GetTableResponse의 기간·캐시 계약](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/schemas.py), [응답 생성 코드](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_table.py)

## 9. 6단계 — 결과를 사용자 답변으로 바꾼다

이 학습용 응답을 설명하는 답변은 다음처럼 구성할 수 있다.

> **예시 데이터에서 2026년 10월 순매출 상위 3개 지역은 다음과 같습니다.**
>
> | 지역 | 순매출 |
> |---|---:|
> | Asia | 1억 2,000만 원 |
> | Europe | 9,000만 원 |
> | North America | 6,000만 원 |
>
> 기준은 한국 영업일 2026-10-01 이상·2026-11-01 미만이며, `sales_daily` 데이터셋(ID 42)의 `net_revenue` 지표를 사용했습니다. 호출 사용자에게 허용된 데이터 범위의 결과입니다.

학습용 숫자이므로 실제 영업 실적이나 실측 결과로 인용하면 안 된다.

이 응답으로는 알 수 없는 것도 있다.

- 전체 지역이 몇 곳인지: `row_count: 3`은 조회 결과의 행 수다.
- 상위 3곳의 전체 매출 점유율: 전체 합계를 조회하지 않았다.
- 전월 대비 증가율: 9월 데이터를 조회하지 않았다.
- 왜 Asia가 가장 높은지: 원인 분석용 데이터를 조회하지 않았다.

**도구의 성공 응답은 숫자의 출처를 제공하지만, AI의 해석까지 자동으로 정확하게 만들어 주지는 않는다.** 답변에서 주장한 내용이 실제 조회 범위를 넘지 않는지 확인해야 한다.

## 10. 실패하면 어떤 분기가 생길까?

```mermaid
flowchart TD
    R["발견 또는 조회 응답"]
    OK{"결과를 설명할 근거가 충분한가?"}
    AM["지표나 소스가 모호함"]
    VA["컬럼 · 기간 · 호환성 오류"]
    AC["접근 거절"]
    EM["정상 실행 · 결과 없음"]
    FA["실행 오류 · 시간 초과"]
    AN["소스 · 조건 · 경고를 포함한 답변"]
    R --> OK
    OK -->|"예"| AN
    OK -->|"후보가 여러 개"| AM --> ASK["사용자에게 의미 확인"]
    OK -->|"입력이 잘못됨"| VA --> FIX["발견 결과로 인자 수정"]
    OK -->|"권한 없음"| AC --> STOP["제약 설명 · 권한 확인"]
    OK -->|"0행"| EM --> EMPTY["조건에 맞는 데이터 없음 설명"]
    OK -->|"실행 실패"| FA --> ERR["오류 설명 · 제한된 재시도 검토"]
```

| 상황 | 피해야 할 행동 | 적절한 다음 행동 |
|---|---|---|
| 지표 이름 중복 | 이름만 보고 다른 데이터셋을 선택 | 정의·통화·소스를 확인 |
| `region`을 찾을 수 없음 | 비슷한 컬럼명을 계속 추측 | 메타데이터를 다시 조회 |
| 접근 거절 | “순매출은 0입니다”라고 답변 | 데이터 없음과 권한 없음 구분 |
| 결과 0행 | 실적이 반드시 0이라고 단정 | 기간·조건·행 접근 범위 확인 |
| 시간 초과 | 큰 쿼리를 무제한 반복 | 범위·실행 상태를 확인하고 재시도 필요성 판단 |
| 캐시 적중 | “지금 원본에서 읽었다”고 표현 | 캐시 재사용 사실을 반영 |
| 결과에 지시문 같은 문자열 | 데이터 값을 새로운 명령으로 실행 | 도구 결과를 데이터로 취급 |

오류 표현은 경로에 따라 구조화된 오류 또는 MCP 오류로 전달될 수 있다. 이 표는 모든 오류가 동일한 JSON 모양으로 반환된다는 뜻이 아니다.

## 11. 다른 도구를 선택하면 무엇이 달라질까?

| 사용자 질문 | 우선 고려할 경로 | 차이 |
|---|---|---|
| “등록된 순매출 지표로 지역별 집계” | `list_metrics` → `get_compatible_dimensions` → `get_table` | 저장 지표와 발견한 식별자를 활용 |
| “이 BigQuery 테이블에서 행 10개만 보여줘” | 연결 확인 → `execute_sql` | SQL과 database_id를 전달하는 별도 경로 |
| “이 차트에 보이는 숫자를 설명해 줘” | `get_chart_info` / `get_chart_data` | 저장된 차트 설정과 실행 문맥이 중요 |
| “지금 대시보드 필터가 적용된 결과” | 대시보드 상태 확인 → scope를 유지한 데이터 조회 | 독립 테이블 조회로 대체하면 화면 숫자와 달라질 수 있음 |

`get_table`이라는 이름은 **임의의 BigQuery 테이블 전체를 덤프하는 도구**라는 뜻이 아니다. 이 문서의 경로에서는 Superset에 등록된 소스의 지표·차원을 조회한다. `execute_sql`과는 필요한 권한과 입력 계약도 다르다.

또한 “한국 영업일의 10월”과 “대시보드에서 사용자가 선택한 시간대의 지난달”은 자동으로 같지 않다. 질문에 화면 문맥이 있으면 이를 별도로 보존해야 한다.

[도구별 권한과 대시보드 scope 문서](https://github.com/apache/superset/blob/master/docs/admin_docs/configuration/mcp-server.mdx)

## 12. 코드에서 이 흐름을 다시 따라가려면

| 순서 | 읽을 파일 | 확인할 질문 |
|---|---|---|
| 1 | [semantic_layer/schemas.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/schemas.py) | 어떤 인자를 보내고 어떤 근거를 돌려받는가? |
| 2 | [list_metrics.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/list_metrics.py) | 지표와 소스가 어떻게 발견되는가? |
| 3 | [get_compatible_dimensions.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_compatible_dimensions.py) | 사용 가능한 차원을 어떻게 찾는가? |
| 4 | [get_table.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/semantic_layer/tool/get_table.py) | 식별자 해석·검증·실행·응답은 어디서 연결되는가? |
| 5 | [common/tabular_query.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/common/tabular_query.py) | 기존 Superset 쿼리·권한 처리 경로로 어떻게 들어가는가? |
| 6 | [utils/cache_utils.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/utils/cache_utils.py) | 캐시 사용 여부가 어떻게 응답에 담기는가? |
| 7 | [server.py](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/superset/mcp_service/server.py) | 클라이언트에게 어떤 도구 표면이 노출되는가? |

보안 동작을 평가하려면 먼저 [SECURITY.md](https://github.com/apache/superset/blob/9bc9b90292d52fc958724627e5b82c810c7fa2e4/SECURITY.md)의 역할·능력 모델을 읽는다. 이 문서는 보안 취약점 분석 보고서가 아니다.

### 실제 실습 기록으로 확장할 때

같은 질문으로 실제 연결을 실행한 뒤 다음 항목을 덧붙이면 된다.

1. 사용한 Superset 버전과 MCP 연결 방식
2. 실제로 선택한 도구와 인자
3. 지표 정의·데이터 소스·시간 설정
4. 응답의 기간·캐시·경고와 반환 행 수
5. AI 최종 답변과 도구 결과의 일치 여부
6. 실패·수정·재시도가 있었다면 그 이유

공개 Wiki에는 토큰·서비스 계정 JSON·실제 고객 데이터 대신 가명과 비식별 예시를 사용한다.

---

**기억할 핵심**: 이 예시는 “질문을 바로 SQL로 번역”하는 한 단계가 아니다. **의미와 데이터 소스를 확인하고 → 유효한 조회 인자를 만들고 → 서버가 검증·실행하고 → 결과의 범위 안에서 설명하는 과정**이다.

기준 소스: [Apache Superset master 커밋 9bc9b90292d5](https://github.com/apache/superset/commit/9bc9b90292d52fc958724627e5b82c810c7fa2e4). 도구 제공 방식과 입력·출력은 이후 버전에서 달라질 수 있다.
