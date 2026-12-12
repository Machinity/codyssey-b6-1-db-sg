# 로컬 환경 구성 가이드

MySQL 8.0을 Docker로 띄우는 방법을 기본으로 안내합니다. Docker를 쓸 수 없으면 3절의 직접 설치 방법을 따릅니다.

## 1. 준비물

| 도구 | 용도 | 비고 |
|---|---|---|
| Docker Desktop | MySQL 8 컨테이너 실행 | macOS·Windows는 Docker Desktop, Linux는 Docker Engine + Compose 플러그인 |
| SQL 클라이언트 (선택) | 쿼리 작성·결과 확인 | MySQL Workbench, DBeaver, DataGrip 중 편한 것 |
| Git | 버전 관리 | |

## 2. Docker로 실행 (권장)

```bash
# 1) 저장소 루트에서 MySQL 컨테이너 시작
docker compose up -d

# 2) 준비됐는지 확인 (STATUS가 Up이면 정상)
docker compose ps

# 3) MySQL 접속
docker compose exec mysql mysql -uroot -proot moosinsa
```

접속 정보 (로컬 실습 전용):

| 항목 | 값 |
|---|---|
| Host | `127.0.0.1` |
| Port | `3306` |
| User / Password | `root` / `root` |
| Database | `moosinsa` |
| 문자셋 | `utf8mb4` / `utf8mb4_0900_ai_ci` |

> 3306 포트를 이미 쓰고 있다면 `docker-compose.yml`의 `"3306:3306"`을 `"3307:3306"`처럼 바꾸고 클라이언트에서 3307로 접속합니다.

### SQL 파일 실행 순서

```bash
docker compose exec -T mysql mysql -uroot -proot moosinsa < schema.sql
docker compose exec -T mysql mysql -uroot -proot moosinsa < data.sql
docker compose exec -T mysql mysql -uroot -proot --table moosinsa < queries.sql
```

`schema.sql`은 매번 처음부터 다시 만들 수 있도록 작성합니다 (4단계에서 `DROP TABLE IF EXISTS` 순서 포함).

### 정리

```bash
docker compose down        # 컨테이너만 중지·삭제 (데이터 유지)
docker compose down -v     # 데이터 볼륨까지 삭제 (완전 초기화)
```

## 3. 직접 설치 (Docker를 못 쓸 때)

- macOS: `brew install mysql@8.0 && brew services start mysql@8.0`
- Windows: [MySQL Installer](https://dev.mysql.com/downloads/installer/)에서 8.0 Server 설치
- 설치 후 DB 생성:
  ```sql
  CREATE DATABASE moosinsa CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
  ```

## 4. 설치 확인

접속 후 아래 결과가 나오면 준비가 끝난 것입니다.

```sql
SELECT VERSION();                       -- 8.0.x
SELECT @@character_set_server;          -- utf8mb4
SELECT @@default_storage_engine;        -- InnoDB (FK가 동작하는 엔진)
```

## 5. 결과 기록 방법

과제는 쿼리마다 실행 결과를 요구합니다. 텍스트 결과는 `--table` 옵션으로 표 형태를 저장합니다.

```bash
docker compose exec -T mysql mysql -uroot -proot --table moosinsa < queries.sql > results/queries_result.txt
```

스크린샷을 쓰면 `results/`에 `q01_basic_where.png`처럼 쿼리 번호를 앞에 붙여 저장합니다.
