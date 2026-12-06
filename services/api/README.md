# 꿀픽(KkulPick) 백엔드 API · DB

담당: 소병선 (백엔드·DB·통합). 회원·상품·고객센터를 **독립 PostgreSQL DB 3개**로 나누고, 앱·크롬 확장·관리자 웹·수집기·분석 작업자가 쓰는 FastAPI 서버를 제공한다. 오래 걸리는 분석은 DB 대기열에 넣고 분석 작업자(`services/dev_runtime/analysis_worker.py`)가 처리한다.

기준: `maintest` 85fa3bc (2026-11-29). 마이그레이션 회원 `member_0007` · 상품 `0016_drop_unused_catalog` · 상담 `support_0002`.

## 1. 디렉토리 구조

```text
services/api/
├── kkulpick/
│   ├── api.py               # 앱 생성, DB 연결 풀 3개, 미들웨어, 수집 관측 수신, 상품 조회
│   ├── limits.py            # 요청 크기 제한(일반 64KB, 분석 multipart 3MB) → 413
│   ├── errors.py            # 공통 오류 응답 {error:{code,message,retryable}, request_id}
│   ├── members.py           # 회원가입·로그인(scrypt)·세션(SHA-256)·프로필·횟수 제한·모의 구독 결제
│   ├── access.py            # 회원·관리자 권한 확인(세션 잠금, 권한 버전)
│   ├── admin_auth.py        # 관리자 가입 신청·로그인·승인/거절
│   ├── admin_cli.py         # 서버 소유자용 관리자 권한 부여·회수 명령
│   ├── accounts.py          # 관리자 회원 목록, 회원 탈퇴, 3개 DB 탈퇴 정리(아웃박스)
│   ├── analyses.py          # 분석 접수·조회·취소, 작업자 내부 API(claim·heartbeat·complete·fail)
│   ├── images.py            # 캡처 이미지 검사(PNG·JPEG·WebP, 2MB)·임시 저장·삭제
│   ├── ingest.py            # 수집 관측 반영(멱등·필드별 관측 시각·격리·툼스톤·이력)
│   ├── extensions.py        # 부가 정보(브랜드·이미지·식품 성분) 반영, 선도착 보관
│   ├── freshness.py         # 생존 확인(listing-checks), 오래됨(stale) 표시
│   ├── catalog_deletion.py  # 판매 상품 삭제(툼스톤·이력 정리)
│   ├── affiliates.py        # 제휴 링크 저장·해제, 기본·제휴 추천 목록
│   ├── adpick.py            # 쇼핑 주소 → 제휴 링크 변환(키는 서버에만)
│   ├── console.py           # 관리자 상품 삭제·통계
│   ├── support.py           # 고객센터 대화·메시지(순번)·운영 설정
│   ├── vectors.py           # 임베딩 모델 계약 등록, 벡터 저장 검사, HNSW 후보 검색
│   ├── maintenance.py       # 유지보수 작업자(보관 기간 정리·탈퇴 정리)
│   ├── models.py, db.py     # 수집 관측 모델, DB 접속 주소
├── migrations/              # 상품 DB Alembic (16개)
├── member_migrations/       # 회원 DB Alembic (7개)
├── support_migrations/      # 상담 DB Alembic (2개)
├── migrate.py               # 3개 DB 마이그레이션 실행(소유자 계정)
├── dev.py                   # DB+API만 단독 실행(init·up·seed·down)
├── fixtures/                # 가상 상품 샘플
└── tests/                   # 계약·DB·업무 테스트
```

분석 작업자와 이미지 정리는 `services/dev_runtime/`, 실행 환경은 `infra/`와 `tools/workspace.py`, DB 초기화는 `infra/db/`에 있다.

## 2. DB 구성

| DB | 테이블 | 담는 것 | 앱 계정 연결 풀 |
| --- | --- | --- | --- |
| `kkulpick_member` | 13 | 회원·세션·알레르기 설정·구독·결제·관리자·탈퇴 대기열·요청 횟수 | 3+1 |
| `kkulpick_catalog` | 18 | 상품·판매처·수집 이력·식품 성분·제휴·분석 대기열·벡터 | 4+2 |
| `kkulpick_support` | 3 | 상담 대화·메시지·운영 설정 | 2+1 |

- DB마다 소유자 계정(`*_owner`, 마이그레이션 전용)과 앱 계정(`*_app`, API·작업자용)을 따로 둔다. 앱 계정은 자기 DB에만 접속하고, 관리자 권한·요금제·모델 계약은 바꿀 수 없다. 쿼리 15초, 대기 트랜잭션 30초 제한.
- DB 사이에는 외래키를 걸 수 없어 회원 번호 같은 참조는 앱 코드가 보장하고, 탈퇴 정리는 `account_deletions` 대기열로 끝까지 처리한다.
- DB 생성·계정·권한: [DB 도구](../../infra/db/README.md). 테이블 구조: `migrations/`, `member_migrations/`, `support_migrations/`.

## 3. 처리 흐름 요약

| 흐름 | 순서 |
| --- | --- |
| 모든 요청 | CORS → 크기 제한(413) → 요청 ID → 로그인·권한(401·403) → Pydantic 검사(422) → 횟수 제한(429, 기본 1분 30회) |
| 로그인 | 아이디로 회원 찾기(없으면 가짜 해시) → scrypt 비교 → `token_urlsafe(32)` 발급, SHA-256만 7일 저장 |
| 분석 접수 `POST /analyses` | 요청자 확인(회원 토큰 또는 `X-Guest-Key`) → 이미지 2MB 검사 → 같은 요청 키면 기존 번호(200)/내용이 다르면 409 → 진행 중 3건 초과 429 → 이미지 형식 검사 후 저장 → `queued` 저장, 202 |
| 분석 처리 | 작업자가 `claim`(FOR UPDATE SKIP LOCKED, 임대 2분) → 비전·추천 요청(15초마다 heartbeat) → `complete`(임대 토큰·판매 중 확인) 또는 `fail`(재시도 5·20·80초, 최대 3회) → 마감 10분 |
| 결과 조회 `GET /analyses/{id}` | 본인 확인 → 그 시점 판매 중 상품으로 카드 생성(무료 3개·프리미엄 5개) → 앱이 0.7초마다 조회 |
| 수집 관측 | 수집기 토큰 → 같은 관측 키·같은 내용이면 200, 다르면 409 → 격리 검사(가격 10배 등 6종) → 필드별 관측 시각이 더 새로운 값만 반영 → 가격·주소·변경 이력 |
| 탈퇴 | 비밀번호 확인 → 회원 DB 한 트랜잭션(개인정보 비움·세션 삭제·구독 종료·정리 대기열) → 유지보수 작업자가 상담 DB → 상품 DB 정리 |
| 유지보수 | 1시간마다 항목별 500개: 품절 24시간 상품, 수집 원문 7일, 이력·툼스톤 90일, 끝난 분석 30일(+캡처), 상담 90일, 관리자 신청 30일, 만료 세션, 횟수 기록 1일, 1시간 지난 캡처 |

## 4. 실행 및 테스트

전체 기능(비전·추천·수집·화면 포함)은 저장소 루트의 [실행 방법](../../실행방법.md)을 따른다. 백엔드와 DB만 띄울 때:

```powershell
# 1) 비밀번호·토큰 생성(.env, 기존 파일은 덮어쓰지 않음)
py services/api/dev.py init
# 2) PostgreSQL → 마이그레이션 → API → 유지보수 작업자 실행
py services/api/dev.py up
# 3) 가상 상품 샘플 적재
py services/api/dev.py seed
# 4) 종료(DB 데이터 유지)
py services/api/dev.py down
```

- API 문서: http://127.0.0.1:8000/docs · 상태: http://127.0.0.1:8000/health (3개 DB 접근 확인)
- 테스트: `services/api`에서 `pip install -r requirements-dev.txt` 후 `python -m pytest tests/test_contract.py`. DB를 쓰는 테스트(`test_database.py` 등)는 격리한 테스트 DB에서만 실행한다.
- CI: `Catalog API integration`, `Database environment`, `Persistent embedding pipeline` 등 워크플로 8개가 main·maintest에 올릴 때 빈 DB에 마이그레이션을 적용하고 통합 테스트를 실행한다.

## 5. 주요 설정 (`services/api/.env`, Git에 올리지 않음)

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `COLLECTOR_TOKEN` | init이 생성 | 수집기 내부 API 인증 |
| `ANALYSIS_WORKER_TOKEN` | `tools/workspace.py init`이 생성 | 분석 작업자 내부 API 인증(32자 이상). `dev.py`만 쓸 때는 직접 추가 |
| `API_PORT` | 8000 | API 포트 |
| `DEV_ORIGINS` | http://localhost:3000 | 허용 화면 주소(쉼표 구분) |
| `CATALOG_URL_HOSTS` | store.example.test | 수집 관측에서 허용하는 판매처 호스트 |
| `AUTH_REQUESTS_PER_MINUTE` | 30 | 1분 요청 횟수 제한 |
| `GUEST_ANALYSES_PER_MINUTE` | 6 | 비회원 분석 1분 제한 |
| `ANALYSIS_RETRY_BASE_SECONDS` | 5 | 분석 재시도 대기 기준(5·20·80초) |
| `CATALOG_PRICE_RATIO` | 10 | 이 배수 이상 가격이 튀면 격리 |
| `CATALOG_STALE_HOURS` | 72 | 마지막 판매 확인 후 이 시간이 지나면 카드에 오래됨 표시 |
| `BILLING_MODE` / `MOCK_PAYMENT_OUTCOME` | disabled / succeeded | 모의 결제 켜기·결과(개발 환경에서만) |
| `RETENTION_BATCH` | 500 | 유지보수 한 번에 정리하는 개수 |

## 6. 관련 문서

| 내용 | 문서 |
| --- | --- |
| 상품 수신·중복 제거·갱신 | [수집 데이터 안내](../../docs/backend/CATALOG_INGESTION.md) |
| 회원·모의 결제·정리 정책·성능 명령 | [DB 운영](../../docs/backend/DB_OPERATIONS.md) |
| 상담·관리자·제휴·탈퇴·분석 작업 | [백엔드 업무](../../docs/backend/INDEPENDENT_BACKEND.md) |
| 백업·복원 검사·장애 진단 | [운영 도구](../../docs/backend/OPERATIONS.md) |
| 요청·응답 규격 | [API 계약 목록](../../contracts/README.md) |
| 임베딩 작업자·추천(담당: 추천 파트) | `maintest`의 `docs/embedding-pipeline.md`, `services/recommendation/README.md` (이 브랜치에는 없음) |
