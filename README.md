# First-In — 식품 창고 재고관리 시스템 (WMS)

식품 회사의 상품을 대신 보관하고 출고해 주는 창고(3PL)를 위한 **창고관리시스템**입니다.
입고부터 재고, 출고까지의 현장 작업을 문서 단위로 관리하고, **여러 작업자가 같은 재고를 동시에 다뤄도 수량이 어긋나지 않도록** 만드는 데 집중했습니다.

- 기간: 2026.09.19 ~ 2026.10.16 (4주, 2일 단위 스프린트)
- 팀: 4명
- 스택: Java 17 · Spring Boot 4.1 · JPA · Flyway · MySQL 8 · React 19 · AWS EC2 · Nginx · GitHub Actions · Prometheus/Grafana/k6
- 배포: https://firstin-wms.com (비용 문제로 서버를 내려 둔 기간에는 접속되지 않습니다)

![웹 관리 화면과 모바일 QR 피킹 화면](docs/images/main.png)

## 시연

**입고 — 입고문서 등록 → 검수 → 추천 칸에 적재**

입고문서를 등록하고, 예정수량으로 검수를 마친 뒤, 시스템이 추천한 칸에 적재하면 문서가 입고완료로 바뀌고 재고가 늘어납니다.

![입고 시연](docs/images/demo-inbound.gif)

**출고 — 출고문서 등록 → 선입선출(FEFO) 할당 → 피킹 → 출고확정**

출고 품목을 고르면 소비기한이 빠른 LOT부터 할당을 추천합니다. 한 LOT로 모자라면 여러 LOT에 나눠 잡고, 피킹리스트를 만들어 집품한 뒤 출고확정하면 입출고이력에 남습니다.

![출고 시연](docs/images/demo-outbound.gif)

> 운영 서버(firstin-wms.com)에서 시연용 더미 데이터로 찍었습니다.

## 저장소 구성

| 폴더 | 내용 |
| --- | --- |
| `wms-core` | Spring Boot 백엔드 (API, 도메인 로직, Flyway 마이그레이션) |
| `frontend` | 관리자 웹 · 작업자 모바일 화면 (React 19 · Vite) |
| `monitoring` | Prometheus · Grafana 측정 환경 (Docker Compose) |
| `scripts/perf` | k6 동시성 측정 스크립트, 측정 전후 DB 검사 SQL, 원본 결과 |
| `docs` | 브랜치·커밋 규칙, 성능 측정 문서 |

## 주요 기능

| 영역 | 기능 |
| --- | --- |
| 기준정보 | 품목 · 거래처(공급사·납품처) · 창고와 칸(로케이션) 관리, 화주(3개)별 데이터 구분 |
| 입고 | 입고문서 등록 · 엑셀 일괄 등록, 검수(예정수량 일괄 적용), **적재 칸 추천**(같은 LOT 칸 → 같은 품목 칸 → 빈 칸 순), 적재 완료 시 자동 입고완료 |
| 출고 | 출고문서 등록 · 엑셀 일괄 등록, **선입선출(FEFO) 할당 추천**, 피킹리스트 생성 · 작업자 배정, 집품, 출고확정 |
| 모바일 | 작업자 피킹 리스트, **칸 · LOT QR 스캔 피킹**(다른 칸을 찍으면 바로 알림) |
| 재고 | 재고현황(LOT · 소비기한 · 칸별), 입출고이력(변동 전후 수량, 근거 문서) |
| 관리자 | 작업자 계정, 감사 로그, QR 라벨 출력, 시연 데이터 초기화 |
| 공통 | JWT 로그인, 권한 검사 · 감사 로그(Spring AOP), 공통 페이징, 공통 응답 · 예외 형식 |

## 시스템 구성

![First-In 시스템 구성도](docs/images/architecture.png)

| 서버 | 역할 | 외부 접속 |
| --- | --- | --- |
| Backend | Nginx(HTTPS 443 진입점) + Spring Boot. `/wms`·`/auth`는 Spring으로, 나머지는 Static 서버로 전달 | 공인 IP(Elastic IP) 1개 |
| Static | React 빌드 파일 제공 | 없음 (Backend에서만 사설 IP로 접근) |
| DB | MySQL 8 (Docker, 볼륨 보존) | 없음 (Backend에서만 사설 IP로 접근) |

- **입구는 하나만 열어 둡니다.** 공인 IP는 Backend 1개뿐이고, Static과 DB는 보안 그룹으로 Backend에서 오는 요청만 받습니다.
- **배포는 자동입니다.** `main`의 CI(커밋 규칙 검사 · 백엔드 빌드와 JUnit · 프론트 lint와 빌드)가 통과하면 GitHub Actions가 jar와 프론트 빌드 파일을 서버로 옮기고 health 체크까지 확인합니다.

## 기술적 고민과 해결

### 1. 같은 재고를 동시에 바꾸면 수량이 어긋나는 문제

- **문제** 단건 테스트에서는 정상이던 적재 · 할당이, 여러 작업자가 같은 입고 건과 재고를 동시에 처리하면 재고가 중복으로 쌓이거나 실제 재고보다 많은 수량이 출고 예정으로 잡혔습니다.
- **측정** k6로 가상 사용자 20명이 같은 입고 건을 동시에 적재하게 했더니 20건 중 10건이 통과해, 80개여야 할 재고가 **10행 800개**로 기록됐습니다.
- **해결** 대기열 · `synchronized` · 비관적 락 · 조건부 UPDATE를 같은 시나리오로 비교한 뒤, 상태 변경과 수량 변경은 **조건부 UPDATE**(조건이 맞을 때만 바꾸고 0행이면 409), 칸 용량처럼 여러 행의 합계를 보는 적재는 **대기열**을 함께 쓰기로 정했습니다.
- **결과** 배포 코드 기준 같은 조건에서 성공 1건 · **1행 80개**, 서버 오류(500) 0건. 적재 응답 시간(p95)도 245ms → 182ms로 줄었습니다.

### 2. 한쪽만 고치면 다른 쪽이 고친 값을 덮어쓰는 문제

- **문제** 할당만 조건부 UPDATE로 고친 상태에서 적재와 할당을 같은 재고에 동시에 보내자, 적재가 읽어 둔 값으로 JPA가 행 전체를 저장하면서 할당이 올린 선점 수량을 되돌렸습니다(재고 130개에 200개 약속).
- **해결** 같은 재고 행을 바꾸는 작업(적재 · 할당 · 출고 · 취소)을 모두 DB에서 계산하는 UPDATE로 맞췄습니다.
- **결과** 적재 10명 + 할당 10명 동시 요청에서 처음으로 정답(수량 130 · 선점 50)이 나왔습니다.

### 3. 모든 요청에 같은 권한 · 기록 규칙 적용

- **문제** 권한 검사와 작업 기록을 컨트롤러마다 직접 넣으면 빠뜨리기 쉽고, 기록 때문에 업무 응답이 느려질 수 있습니다.
- **해결** `@AdminOnly` · `@AuditLog` 어노테이션과 Spring AOP로 분리했습니다. 권한이 없으면 403으로 막고 그 시도도 실패로 기록합니다. 감사 로그는 DB를 거치지 않고 비동기 로깅으로 파일에 남겨 업무 응답을 막지 않습니다.

> 측정 방법과 회차별 원본은 [docs/성능측정](docs/성능측정)과 [scripts/perf](scripts/perf)에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 4.1, Spring Data JPA, Validation, Spring AOP, springdoc(Swagger) |
| DB | MySQL 8, Flyway |
| 인증 | JWT, BCrypt |
| Frontend | React 19, React Router 7, Vite, axios, html5-qrcode |
| 인프라 · 배포 | AWS EC2 3대(VPC), Nginx, Let's Encrypt(HTTPS), Docker, GitHub Actions(CI/CD) |
| 측정 · 운영 | k6, Prometheus, Grafana, Spring Actuator |
| 협업 | Jira, Confluence, Git hook(커밋 규칙 검사) |

## 팀

| 이름 | GitHub | 담당 |
| --- | --- | --- |
| 신승민 (팀장) | [@SeungMinShin01](https://github.com/SeungMinShin01) | 프로젝트 구조 · 입출고 문서, AWS 인프라 · CI/CD, 권한 · 감사 로그(AOP), 동시성 측정, 모니터링, 공통 페이징 |
| 조현우 | [@hanwooya361](https://github.com/hanwooya361) | 입고(검수 · 적재 · 재고 조회), 적재 동시성, JWT 로그인 |
| 김지환 | [@jihwangim09-design](https://github.com/jihwangim09-design) | 출고(할당 · 피킹 · 출고확정), 할당 · 출고 동시성 |
| 권유린 | [@yurin0109](https://github.com/yurin0109) | 기준정보(품목 · 거래처 · 칸) 화면과 API |

<details>
<summary><b>실행 방법</b></summary>

사전 준비: JDK 17, Node.js, Docker

```bash
# 1. MySQL (3307)
docker compose up -d

# 2. 백엔드 (8080) — Flyway가 스키마와 시연 데이터를 넣습니다
./gradlew :wms-core:bootRun

# 3. 프론트 (5173) — /wms, /auth 요청은 8080으로 넘어갑니다
cd frontend
npm install
npm run dev
```

</details>

<details>
<summary><b>측정 (Before / After)</b></summary>

| 도구 | 주소 | 용도 |
| --- | --- | --- |
| Prometheus | http://localhost:9090 | 서버 지표 수집 |
| Grafana | http://localhost:3000 | 응답 시간(p95) · 커넥션 · 대기열 그래프 |
| k6 | 명령으로 실행 | 동시 요청으로 정합성 · 응답 시간 측정 |

```bash
cd monitoring
docker compose up -d
```

측정 순서: 시연 데이터를 다시 넣고 → k6 실행 → 측정 전후 DB 상태를 `scripts/perf/check_*.sql`로 비교 → 같은 스크립트로 수정 전후 코드를 번갈아 측정합니다.

</details>

<details>
<summary><b>개발 규칙 (브랜치 · 커밋)</b></summary>

- **브랜치** `main`(배포) ← `develop`(유일한 통합 브랜치) ← `feature/*`(담당별). 스토리 하나가 끝날 때마다 develop에 병합하고, develop · main에는 직접 커밋하지 않습니다.
- **커밋 메시지** `종류(범위): 내용` 형식이며 Git hook과 CI가 검사합니다. 예: `fix(outbound): 출고문서 목록에 배송지 주소·연락처 표시`
- 자세한 규칙: [docs/commit_message_rules.md](docs/commit_message_rules.md)

</details>
