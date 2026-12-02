# MD Decision Lab

판매·재고 데이터를 MD의 **상품 탐색 → 재고 판단 → 전략 비교 → 실행 기록 → 다음 시즌 기획**으로 연결한 의사결정 지원 프로젝트입니다.

> 이 저장소는 완성된 HTML 포트폴리오와 발표용 산출물을 보관합니다. 실제 데이터 처리·분석 과정은 포트폴리오 화면에 정리되어 있으며, 저장소에는 결과 화면과 프론트엔드 동작 코드가 포함되어 있습니다.

## 1. 프로그램 기획 의도

MD 업무에서 반복되는 판매·재고 확인을 데이터 분석 프로젝트로 구조화하고, 감각이나 단순 조회에 의존하던 판단을 비교 가능한 수치와 기록으로 바꾸는 것이 목표입니다.

### 해결하려는 문제

- 여러 화면과 파일을 오가며 상품별 판매·재고·입고 정보를 확인해야 함
- 판매량만으로는 추가 매입이나 할인 여부를 판단하기 어려움
- 전략을 실행하기 전 예상 판매량, 손익, 잔여 재고를 비교하기 어려움
- 판단 이유와 실행 결과가 분리되어 사후 회고에 활용하기 어려움
- 다음 시즌 기획 시 지난 시즌과 최근 판매 흐름을 함께 보기 어려움

### 제품 목표

1. 판매 변화와 재고 위험이 있는 상품을 먼저 발견한다.
2. 판매 속도, 현재 재고, 발주·입고 조건을 함께 확인한다.
3. 할인·노출·라이브·추가 매입 등 전략을 시나리오로 비교한다.
4. 선택 이유와 실행 계획을 저장하고 이후 결과와 비교한다.
5. 유사 상품의 시즌 흐름을 바탕으로 다음 시즌 후보와 준비 물량을 검토한다.

## 2. 프로젝트 범위와 데이터 원칙

### 데이터 파이프라인

```text
H&M 원본 거래 데이터
  ↓
분석 범위 선정
  ↓
상품·일자·채널 기준 정제 및 집계
  ↓
운영 사례 46종 선별
  ↓
재고·발주·입고·가격·원가 운영 조건 생성
  ↓
SKU / 수불 / 발주-입고 / 음수 재고 / 정보 누출 QA
  ↓
SQLite 분석 DB → MD 의사결정 화면
```

### 파이프라인 주요 수치

| 단계 | 내용 | 규모 또는 결과 |
|---|---|---:|
| 원본 | `transactions_train.csv`, `articles.csv` | 거래 31,788,324건 · 상품 105,542종 |
| 분석 범위 | 여성복 3개 섹션, 2019·2020년 7~8월 | 기준일 2020-08-31 |
| 정제·집계 | 상품·일자·채널 단위 집계 | 90,754행 · 286종 |
| 운영 사례 | 판매 변화 유형 기반 기능 검증 사례 | 46종 |
| 운영 조건 | 상품 정책·재고 수불·발주·가격/원가 구간 | 46행 · 3,864행 · 92행 · 52행 |
| 품질 검증 | SKU, 수불, 발주↔입고, 음수 재고, 정보 누출 검사 | 검증 실패 0건 |

### 실제 데이터와 시뮬레이션 데이터의 구분

- **실제 관측값**: H&M 상품 정보와 거래·판매 기록
- **운영 시뮬레이션값**: 재고, 발주, 입고일, 리드타임, 원화 판매가, 원가, 상품 상태
- 운영 시뮬레이션값은 관측 판매를 제약조건으로 생성한 분석·기능 검증용 값이며, 실제 H&M의 운영 데이터나 확정 발주 결과를 의미하지 않습니다.

## 3. 개념 ERD

실제 운영 DB의 전체 DDL이 저장소에 포함되어 있지 않기 때문에, 아래 ERD는 화면과 데이터 파이프라인에서 확인되는 업무 도메인을 기준으로 정리한 **개념 ERD**입니다. 실제 구현 시에는 분석용 집계 테이블과 화면 조회용 뷰가 추가될 수 있습니다.

```mermaid
erDiagram
    PRODUCT ||--o{ SALES_RECORD : has
    PRODUCT ||--o{ INVENTORY_TRANSACTION : changes
    PRODUCT ||--o{ PURCHASE_ORDER : ordered
    PURCHASE_ORDER ||--o{ INBOUND_PLAN : receives
    PRODUCT ||--o{ PRICE_COST_PERIOD : priced_by
    PRODUCT ||--o{ DECISION_RECORD : reviewed_in
    DECISION_RECORD ||--o{ EXECUTION_PLAN : leads_to
    DECISION_RECORD ||--o{ REVIEW_RECORD : evaluated_by
    PRODUCT ||--o{ SEASON_PLAN_ITEM : proposed_for

    PRODUCT {
        string product_id PK
        string product_name
        string product_type
        string section
        string colour
        string garment_group
    }
    SALES_RECORD {
        string sales_id PK
        string product_id FK
        date sold_at
        string channel
        int units
    }
    INVENTORY_TRANSACTION {
        string transaction_id PK
        string product_id FK
        date occurred_at
        string transaction_type
        int quantity
        int stock_after
    }
    PURCHASE_ORDER {
        string order_id PK
        string product_id FK
        date ordered_at
        int quantity
        int lead_days
    }
    INBOUND_PLAN {
        string inbound_id PK
        string order_id FK
        date expected_at
        int quantity
        string status
    }
    PRICE_COST_PERIOD {
        string price_cost_id PK
        string product_id FK
        date valid_from
        date valid_to
        decimal selling_price
        decimal unit_cost
    }
    DECISION_RECORD {
        string decision_id PK
        string product_id FK
        date decision_date
        string strategy
        int expected_units
        string reason
    }
    EXECUTION_PLAN {
        string execution_id PK
        string decision_id FK
        date planned_order_date
        date planned_inbound_date
        int quantity
        string memo
    }
    REVIEW_RECORD {
        string review_id PK
        string decision_id FK
        int actual_units
        int actual_stock
        decimal actual_profit
        string note
    }
    SEASON_PLAN_ITEM {
        string season_plan_id PK
        string product_id FK
        string target_season
        int target_units
        string rationale
    }
```

### ERD 관계 해석

- `PRODUCT`는 판매, 재고 변동, 발주, 가격·원가, 판단 기록의 기준이 되는 상품 마스터입니다.
- `SALES_RECORD`는 상품별 기간 판매량과 동종 상품 순위·판매 추세 계산의 원천입니다.
- `INVENTORY_TRANSACTION`, `PURCHASE_ORDER`, `INBOUND_PLAN`은 현재 재고와 미래 공급 가능량, 재고 공백을 계산하는 운영 영역입니다.
- `PRICE_COST_PERIOD`는 할인율과 원가를 반영한 전략별 매출총이익 계산에 사용됩니다.
- `DECISION_RECORD`는 당시의 기준일, 전략, 예상 판매량, 선택 이유를 고정하는 판단 이력입니다.
- `EXECUTION_PLAN`과 `REVIEW_RECORD`는 판단 이후 실행 계획과 예상값-실제값 회고를 연결합니다.
- `SEASON_PLAN_ITEM`은 유사 상품의 시즌 흐름을 다음 시즌 후보와 준비 물량으로 연결합니다.

## 조작

- 왼쪽 목차: 원하는 페이지로 바로 이동
- 이전·다음 버튼 또는 키보드 `←` `→`: 슬라이드 이동
- `Home` / `End`: 처음·마지막 페이지 이동
- 전체 화면: 왼쪽 아래 `전체 화면` 선택

`dist` 폴더와 내부 `assets` 폴더를 함께 보관해야 모든 슬라이드가 표시됩니다.

## GitHub Pages 배포

이 저장소는 GitHub Actions를 통해 `dist` 폴더를 GitHub Pages의 사이트 루트로 배포합니다. 따라서 배포된 주소에서 별도로 `dist/index.html`을 입력하지 않아도 `index.html`이 자동으로 열립니다.

- 배포 주소: <https://jeongminimi.github.io/MD-HTML_PPT/>
- 트리거: `main` 브랜치에 push하거나 Actions에서 수동 실행
- 배포 대상: `dist/`
- 워크플로: [deploy-pages.yml](./.github/workflows/deploy-pages.yml)

저장소 설정에서 최초 1회 **Settings → Pages → Build and deployment → Source: GitHub Actions**를 선택해야 합니다. 이후 `main`에 push하면 Actions가 자동으로 배포합니다.
