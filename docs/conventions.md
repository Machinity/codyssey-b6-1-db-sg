# 컨벤션

0단계(2026-12-12)에서 확정한 규칙입니다. 이후 단계의 모든 SQL과 문서는 이 규칙을 따릅니다.
규칙을 바꿀 때는 이 문서를 먼저 고치고, 커밋 메시지에 이유를 남깁니다.

## 1. 결정 요약

| 항목 | 결정 | 이유 |
|---|---|---|
| DBMS | MySQL 8.0 | 원래 moosinsa와 같은 DB, 실무 수요가 크고 FK·인덱스·EXPLAIN 검증이 모두 가능 |
| 폴더 구조 | 제출물은 루트, 설계 문서는 `docs/` | 과제 제출 형식과 일치, 채점자가 바로 찾음 |
| 테이블 이름 | snake_case **복수형** | MySQL 진영에서 흔하고 `order` 같은 예약어 충돌을 피함 |
| PK 이름 | `<테이블 단수형>_id` | PK와 FK 이름이 같아져 조인이 읽기 쉬움 |
| 제약조건 이름 | 접두어를 붙여 명시 | 에러 메시지에서 어떤 제약인지 바로 보임 |
| 시간 컬럼 | 모든 테이블에 `created_at`, `updated_at` | 데이터 변경 추적의 최소 단위 |
| 커밋 | Conventional Commits (영문 타입 + 한국어 설명) | 업계 표준, 이력 검색이 쉬움 |
| 브랜치 | Git Flow + `feature/stage<N>-<목표>` | 단계 번호와 목표가 이름만으로 보이고, `main`은 완성본만 유지 |

## 2. 네이밍

### 공통
- 모두 **소문자 snake_case**, 영문만 사용합니다.
- 약어는 널리 쓰이는 것만 씁니다 (`amr`, `qty`는 허용. 임의 축약은 금지).
- SQL 예약어(`order`, `status`처럼 애매한 것 포함)는 단독 이름으로 쓰지 않습니다.

### 테이블
- 복수형: `shoes`, `orders`, `order_items`, `zones`
- 다대다 연결 테이블: `<테이블A단수>_<테이블B복수>` (예: `shoe_tags`)

### 컬럼
| 종류 | 규칙 | 예시 |
|---|---|---|
| PK | `<테이블 단수형>_id` | `orders.order_id` |
| FK | 참조하는 PK와 **같은 이름** | `order_items.order_id` |
| 같은 테이블을 두 번 참조 | `<역할>_<PK이름>` | `from_zone_id`, `to_zone_id` |
| 불리언 | `is_` / `has_` 접두어 | `is_active` |
| 일시 | `_at` 접미어 | `paid_at`, `delivered_at` |
| 날짜만 | `_date` 접미어 | `release_date` |
| 수량·금액 | 단위를 이름에 드러냄 | `quantity`, `price_krw` |
| 상태값 | `_status` 접미어 | `order_status` |

### 제약조건·인덱스
| 종류 | 규칙 | 예시 |
|---|---|---|
| PK | `pk_<테이블>` | `pk_orders` (MySQL은 PK 이름을 무시하고 `PRIMARY`로 저장) |
| FK | `fk_<자식테이블>_<부모테이블>` | `fk_order_items_orders` |
| UNIQUE | `uk_<테이블>_<컬럼>` | `uk_shoes_sku` |
| CHECK | `ck_<테이블>_<컬럼>` | `ck_order_items_quantity` |
| 인덱스 | `idx_<테이블>_<컬럼>[_<컬럼>]` | `idx_orders_created_at` |

같은 부모를 두 번 참조하면 FK 이름 끝에 역할을 붙입니다 (예: `fk_moves_zones_from`).

## 3. 시간 컬럼

- 모든 테이블에 `created_at`, `updated_at`을 둡니다. 둘 다 `NOT NULL`입니다.
- 기본값은 `CURRENT_TIMESTAMP`, `updated_at`은 `ON UPDATE CURRENT_TIMESTAMP` (`-- [MySQL]` 표시).
- 삭제는 실제 `DELETE`로 처리합니다 (소프트 삭제 `deleted_at`은 쓰지 않음).
- 업무상 의미가 있는 시각(`paid_at` 등)은 감사용 컬럼과 별개로 따로 둡니다.
- 컬럼 타입(`DATETIME` 또는 `TIMESTAMP`)은 4단계 물리 설계에서 결정합니다.

## 4. SQL 작성 규칙

- 키워드는 **대문자**, 식별자는 소문자: `SELECT shoe_id FROM shoes WHERE ...`
- 들여쓰기는 공백 4칸, 절(`SELECT`, `FROM`, `WHERE`, `JOIN` ...)마다 줄을 바꿉니다.
- `SELECT *`는 쓰지 않고 컬럼을 나열합니다 (확인용 쿼리는 예외).
- 조인에는 테이블 별칭을 붙이고 `JOIN ... ON`을 씁니다 (`FROM a, b WHERE` 방식 금지).
- 표준 SQL을 우선하고, MySQL 전용 문법에는 줄 끝에 `-- [MySQL]` 주석을 답니다.
  - 예: `AUTO_INCREMENT`, `ON UPDATE CURRENT_TIMESTAMP`, `ENGINE=InnoDB`, `LIMIT`(표준은 `FETCH FIRST`)
- 쿼리마다 위에 번호와 한 줄 설명을 답니다.
  ```sql
  -- Q01. [기본 조회] 재고가 남아 있는 신발을 가격 낮은 순으로 10개 조회
  ```
- 파일은 UTF-8, 줄바꿈 LF, 문장 끝은 항상 `;`.
- View, 저장 프로시저, 트리거는 쓰지 않습니다 (과제 제외 범위).

## 5. 커밋 규칙

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) 형식을 따릅니다.

```
<type>(<scope>): <한국어 설명>

<본문: 무엇을, 왜 바꿨는지 (선택)>
```

| type | 용도 |
|---|---|
| `feat` | 테이블·쿼리·데이터 추가 |
| `fix` | 잘못된 SQL·데이터 수정 |
| `docs` | 문서 추가·수정 |
| `refactor` | 동작은 같고 구조만 바꿈 (이름 변경, 정리) |
| `test` | 검증용 쿼리·실험 추가 |
| `chore` | 설정, 폴더, 도구 |

scope 예시: `schema`, `data`, `queries`, `results`, `docs`, `env`

```
feat(schema): 주문·주문상세 테이블 추가
docs(requirements): 시나리오 2-1 DB 접점 정리
fix(data): order_items 수량 음수 데이터 수정
```

## 6. 브랜치 전략 (Git Flow)

1단계(2026-12-12)에 추가한 규칙입니다.

### 브랜치 종류

| 브랜치 | 갈라지는 곳 → 합치는 곳 | 용도 |
|---|---|---|
| `main` | — | 제출 가능한 완성본만. 직접 커밋 금지 |
| `develop` | `main` → `main` (release 경유) | 다음 제출본을 모으는 통합 브랜치. 단계 PR은 여기로 |
| `feature/*` | `develop` → `develop` | 단계 하나, 또는 단계 안의 작업 하나 |
| `release/*` | `develop` → `main` + `develop` | 제출 전 마무리(README 정리, 최종 검증) |
| `hotfix/*` | `main` → `main` + `develop` | 제출본의 긴급 수정 |

### 이름 규칙

| 종류 | 형식 | 예시 |
|---|---|---|
| 단계 작업 | `feature/stage<N>-<목표>` | `feature/stage1-requirements-analysis` |
| 단계 안의 추가 작업 | `feature/stage<N>-<목표>-<세부>` | `feature/stage6-queries-aggregation` |
| 릴리스 | `release/v<주>.<부>.<수>` | `release/v1.0.0` |
| 긴급 수정 | `hotfix/<무엇을-고치는지>` | `hotfix/fix-fk-order-in-data-sql` |

- `<목표>`는 영문 소문자 kebab-case, 2~4단어로 그 단계의 **목적**을 씁니다.
- 단계 번호는 README의 "진행 단계" 표와 같습니다.

| 단계 | 브랜치 이름 |
|---|---|
| 0 | `feature/stage0-environment-setup` |
| 1 | `feature/stage1-requirements-analysis` |
| 2 | `feature/stage2-conceptual-design` |
| 3 | `feature/stage3-logical-design` |
| 4 | `feature/stage4-physical-schema` |
| 5 | `feature/stage5-sample-data` |
| 6 | `feature/stage6-core-queries` |
| 7 | `feature/stage7-verification` |
| 8 | `feature/stage8-report-erd` |

### 흐름

1. `develop`에서 `feature/stage<N>-...`를 만든다.
2. 작업을 커밋하고 `develop`으로 PR을 연다. 사용자가 검토 후 병합한다.
3. 과제 제출 시점에 `release/v1.0.0`을 만들어 마무리하고 `main`에 병합, 태그 `v1.0.0`을 단다.
