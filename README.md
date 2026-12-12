# moosinsa DB — AMR 무인 신발 매장 데이터베이스 설계

> 코디세이 B6-1 과제 「정보를 깔끔하게 정리하는 디지털 서랍장」 수행 저장소
> (SQL 기반 DB 실습, 백엔드 프레임워크 미사용)

## 프로젝트 소개

**moosinsa**는 AMR(자율이동로봇)이 창고에서 신발을 꺼내 고객에게 배송하는 무인 신발 매장입니다.
이 저장소는 기존 프로젝트의 시퀀스 다이어그램을 근거로 DB를 **요구사항 분석부터 다시 설계**한 결과물입니다.

다루는 업무 시나리오:

| # | 시나리오 | 요약 |
|---|---|---|
| 1 | 입고 | 신발이 매장에 들어와 보관 구역에 적재됨 |
| 2-1 | 시착 요청·배송 | 고객이 시착을 요청하면 AMR이 신발을 가져다줌 |
| 2-2 | 결제 | 시착 후 구매 결정 및 결제 |
| 3 | 검색·추천 | 고객이 신발을 검색하고 추천을 받음 |
| 4 | 회수 | 구매하지 않은 신발을 AMR이 회수해 재보관 |

## 기술 스택

- **DBMS**: MySQL 8.0 (Docker로 로컬 실행)
- **언어**: 표준 SQL 우선, MySQL 전용 문법은 `-- [MySQL]` 주석으로 표시
- 사용하지 않는 것: View, 저장 프로시저, 트리거, 백엔드 프레임워크 (과제 제외 범위)

## 저장소 구조

```
.
├── README.md
├── docker-compose.yml     # 로컬 MySQL 8 실행 설정
├── schema.sql             # (4단계) 테이블·제약조건·인덱스 DDL
├── data.sql               # (5단계) 샘플 데이터, 부모 테이블부터 입력
├── queries.sql            # (6단계) 과제 요구 쿼리 15개 이상
├── results/               # (6~7단계) 쿼리별 실행 결과
├── erd/                   # (8단계) ERD 이미지
└── docs/
    ├── conventions.md     # 네이밍·SQL 작성·커밋 규칙
    └── setup.md           # 로컬 환경 구성 가이드
```

과제 제출물(`schema.sql`, `data.sql`, `queries.sql`, `results/`)은 바로 찾을 수 있도록 루트에 둡니다.

## 진행 단계

| 단계 | 내용 | 산출물 | 상태 |
|---|---|---|---|
| 0 | 환경·컨벤션 세팅 | `docs/conventions.md`, `docs/setup.md` | ✅ |
| 1 | 요구사항 분석 (시퀀스별 DB 접점 도출) | `docs/01_requirements.md` | ⬜ |
| 2 | 개념 설계 (엔티티·관계) | `docs/02_conceptual.md` | ⬜ |
| 3 | 논리 설계·정규화·설계 결정 기록(ADR) | `docs/03_logical.md` | ⬜ |
| 4 | 물리 설계 | `schema.sql` | ⬜ |
| 5 | 샘플 데이터 | `data.sql` | ⬜ |
| 6 | 쿼리 작성·결과 기록 | `queries.sql`, `results/` | ⬜ |
| 7 | 검증 (트랜잭션, EXPLAIN, FK 에러 실험) | `docs/07_verification.md` | ⬜ |
| 8 | 보너스 리포트·ERD·README 완성 | `docs/08_report.md`, `erd/` | ⬜ |

## 빠른 시작

```bash
docker compose up -d
docker compose exec -T mysql mysql -uroot -proot moosinsa < schema.sql
docker compose exec -T mysql mysql -uroot -proot moosinsa < data.sql
```

자세한 내용은 [docs/setup.md](docs/setup.md)를 참고하세요.
