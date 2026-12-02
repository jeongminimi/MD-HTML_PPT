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

## 4. 핵심 기능

### 4.1 상품 탐색과 우선순위

- 상품명·상품 번호·종류·섹션 검색
- 최근 30일 판매량과 현재 재고 기준 정렬
- 판매 변화 또는 재고 위험이 있는 상품을 오늘의 우선 확인 목록으로 표시
- 동종 상품의 최근 7일·14일 판매량과 순위 비교

### 4.2 재고 판단

- 일별 판매 수요와 재고 흐름 비교
- 발주일, 입고 예정일, 입고 수량 확인
- 리드타임을 반영한 입고 전 재고 공백 탐지
- 이후 관측 판매와 계획 공급량을 비교해 부족 가능성 확인

### 4.3 전략 입력과 손익 비교

MD가 다음 전략 중 하나를 선택하고 예상 판매량과 조건을 입력합니다.

- 가격 할인
- 온라인 기획전
- 상품 노출
- 라이브 노출
- 추가 매입

입력 조건을 기준으로 예상 판매량, 예상 매출, 매출총이익, 잔여 재고를 기준안과 비교합니다. 화면에 표시되는 결과는 입력 조건에 따른 시나리오 추정치입니다.

### 4.4 판단 기록과 회고

- 기준일 당시 판매·재고·예상 손익 저장
- 선택 전략과 선택 이유 기록
- 발주·입고·프로모션 실행 계획 연결
- 이후 실제 판매·재고·손익과 예상값 비교

### 4.5 다음 시즌 기획

- 유사 상품 2~5종의 시즌별 주차 판매량 비교
- 최근 14일 판매 속도 유지 또는 지난해 계절 보정 방식의 판매 추정
- 상품군별 최근 30일·직전 30일·지난 시즌 판매 흐름 비교
- 기획 후보와 다음 시즌 준비 물량 검토

## 5. 핵심 코드와 구현 포인트

### 5.1 전략별 매출총이익 계산

```python
price = round(unit_price * (1 - discount_pct / 100), 2)
profit = expected_units * (price - unit_cost) if feasible else None
```

할인율을 적용한 판매가와 단위 원가의 차이에 예상 판매량을 곱합니다. 계산에 필요한 재고·가격·원가 조건이 부족하면 임의의 수치를 만들지 않고 결과를 비워 두는 방향으로 설계했습니다.

### 5.2 입고 전 재고 공백 확인

```python
if expected_units * day > supply * 30:
    first_gap = first_gap or date
```

날짜별 예상 수요와 공급 가능량을 비교해 입고 전 재고 부족이 처음 발생하는 시점을 찾습니다. 실제 구현에서는 발주·입고 일정과 현재 재고를 함께 반영합니다.

### 5.3 동종 상품 순위와 발주 검토량

```python
rank = 1 + sum(other > units_14d for other in peer_units)

review_units = max(
    0,
    ceil(avg_14d * (lead_days + 7)) - stock - inbound,
)
```

동종 상품 중 판매량이 더 큰 상품의 수를 이용해 순위를 계산하고, 리드타임과 추가 안전 기간 동안 필요한 수량에서 현재 재고와 예정 입고량을 차감해 검토 수량을 계산합니다. 이는 확정 발주량이 아니라 MD 검토를 돕는 기준값입니다.

### 5.4 포트폴리오 화면 동작 코드

현재 저장소의 `dist/app.js`는 다음 UI 기능을 담당합니다.

- 16개 슬라이드의 목차와 현재 위치 동기화
- Intersection Observer 기반 현재 슬라이드 표시
- 키보드·마우스 휠·목차를 이용한 슬라이드 이동
- 전략 입력 화면과 시즌 기획 화면의 이미지 탭 전환
- 이미지 확대 라이트박스
- 모바일 목차 열기·닫기
- 전체 화면 모드

`tools/generate_data_pipeline.py`는 Pillow를 사용해 데이터 파이프라인 설명 이미지인 `dist/assets/evidence/data-pipeline.png`를 생성하는 보조 스크립트입니다.

## 6. 기술 스택

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Visualization**: HTML 기반 발표 화면, PNG 증거 이미지
- **Data processing**: CSV 정제·집계 과정, Python 보조 스크립트
- **Analysis DB concept**: SQLite
- **Image generation**: Python Pillow
- **Source data**: H&M 공개 패션 상품·거래 데이터셋 기반 분석

## 7. 실행 방법

별도 빌드 서버 없이 정적 파일로 실행할 수 있습니다.

1. 저장소를 내려받습니다.
2. [dist/index.html](./dist/index.html)을 브라우저에서 엽니다.
3. `dist` 폴더와 `dist/assets` 폴더를 함께 유지합니다.

```text
html_portfolio/
├─ README.md
├─ dist/
│  ├─ index.html
│  ├─ app.js
│  ├─ styles.css
│  └─ assets/
└─ tools/
   └─ generate_data_pipeline.py
```

### 조작 방법

- 왼쪽 목차: 원하는 섹션으로 이동
- `↑` / `↓`, `PageUp` / `PageDown`: 이전·다음 슬라이드
- `Home` / `End`: 처음·마지막 슬라이드
- 마우스 휠: 데스크톱에서 슬라이드 이동
- 이미지 클릭: 확대 보기
- 왼쪽 아래 `전체 화면`: 전체 화면 전환

## 8. 한계와 향후 개선

- 현재 저장소는 발표·포트폴리오용 정적 결과물 중심이며, 실제 운영 서비스용 인증·권한·API·배포 서버는 포함하지 않습니다.
- 운영 시뮬레이션값과 실제 관측값을 별도 스키마와 메타데이터로 관리하면 데이터 신뢰성을 더 명확하게 유지할 수 있습니다.
- 실제 DB DDL과 마이그레이션 파일을 추가하면 개념 ERD를 물리 ERD로 확정할 수 있습니다.
- 전략별 예상 판매량을 입력값 중심이 아니라 과거 유사 사례 기반 모델로 추정하면 시나리오 자동화 수준을 높일 수 있습니다.
- 판단 기록의 예상값과 실제값을 누적하면 전략별 적중률과 회고 지표를 추가할 수 있습니다.

## 9. 문서 정보

- 프로젝트명: **MD Decision Lab**
- 문서 목적: 취업·포트폴리오 제출 및 협업자용 기술 문서
- 기준일: 2020-08-31 데이터 분석 시나리오
- 화면 구성: 16개 발표 슬라이드
