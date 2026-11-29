# 꿀픽(KkulPick) 실시간 쇼핑몰 상세페이지 성분표 추출 비전 AI 파이프라인

이커머스 상세페이지 스크롤 스트리밍 중 실시간으로 **원재료명·전성분표**를 검출·정제하고, 첫 화면에서 **전 쇼핑몰 레이아웃 기반 상품명 추출 및 품목 분류(일반 상품 0초 조기 종료)** 를 수행하는 3-Phase 비동기 비전 AI 백엔드입니다.

---

## 1. 디렉토리 구조

```text
kkulpick_vision/
├── app/
│   ├── __init__.py
│   ├── main.py            # FastAPI 엔드포인트 (/init, /frame, /status) 및 서비스 토큰 인증
│   ├── config.py          # Redis URL, 25프레임 타임아웃, ROI/CLAHE·캔버스 고정 상수
│   ├── schemas.py         # Pydantic 요청 DTO 및 최종 5필드 응답 JSON 규격
│   ├── celery_app.py      # Celery 인스턴스 및 워커 시작 시 OCR 싱글톤 프리로드
│   ├── tasks.py           # Celery 비동기 태스크 (품목 조기 종료, ROI 분석, Lua 원자 마감)
│   └── vision/
│       ├── __init__.py
│       ├── preprocessor.py # OpenCV 가로 타일링, 앵커 ROI 크롭 & 원본 메모리 즉시 해제, CLAHE 전처리
│       └── ocr_engine.py   # PaddleOCR/WinOCR 싱글톤, 레이아웃 삼각측량 상품명·품목 분류, 2단 표 성분 정제
├── tests/
│   ├── test_clean_ingredients.py  # 괄호·1글자 알레르기·산 성분 보존 회귀 테스트 (#62)
│   ├── test_frame_lifecycle.py    # OCR 예외 마감·Lua 원자 마감 경쟁 방어 테스트 (#64)
│   ├── test_service_auth.py       # 서비스 토큰 인증 및 개발 우회 테스트
│   └── test_title_and_category.py # 전 쇼핑몰 상품명·품목 분류·2단 성분표·조기 종료 테스트
├── pytest.ini
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

---

## 2. 3-Phase 파이프라인 아키텍처 요약

1. **[Phase 1] 첫 화면 분석 및 일반 상품 즉시 종료 (`POST /api/v1/vision/init`)**
   - Redis에 세션 상태를 초기화하고, `product_name` 미수신 시 첫 화면에서 **구매 버튼·대표 판매가·별점 삼각측량**으로 전 쇼핑몰 상품명을 추출합니다.
   - 상품명·카테고리 경로·화면 스펙 문맥을 종합해 `food` / `cosmetic` / `general_product` / `unknown`으로 분류하며, **명확한 일반 상품(`general_product`)은 프레임 탐색 없이 즉시 `status: "success"`, `ingredients: []`로 조기 종료**합니다.
2. **[Phase 2] 실시간 스크롤 프레임 성분표 분석 (`POST /api/v1/vision/frame`)**
   - 스크롤 중 들어오는 프레임을 수신 즉시 Celery 큐에 적재하고 **HTTP 202 Accepted**를 반환합니다.
   - OpenCV 가로 타일링(1600px, 겹침 200px)으로 `'원재료명'`, `'전성분'`, `'모든 성분'`, `'알레르기 유발물질'` 등 다중 앵커를 탐색하며, `'상세설명 참조'` 빈 표는 자동 우회합니다.
   - 2단 표 세로 중앙 정렬에 대응해 앵커 상단 `160px` ~ 하단 `520px` ROI만 복사하고 원본 배열은 즉시 메모리 해제(`del` + `gc.collect()`)한 뒤, 다음 행 헤더(`생산자 및 소재지` 등)에서 정지해 CLAHE·샤프닝·정규식 정제로 중복 없는 성분 리스트를 도출합니다.
3. **[Phase 3] 조기 종료(Early Exit) 및 최종 5필드 JSON 반환 (`GET /api/v1/vision/status/{session_id}`)**
   - **시나리오 A (Early Exit)**: 성분 추출 성공 시 Redis Lua 스크립트로 원자적 `"success"` 마감 및 `early_exit_flag="1"` 설정으로 잔여 큐 스킵.
   - **시나리오 B (EOF)**: `is_last_frame == True`까지 미발견 시 `"analysis_unavailable"` 반환.
   - **시나리오 C (Hard Timeout)**: `frame_count`가 **25프레임**에 도달할 때까지 미발견 시 서버 보호를 위해 강제 종료.
   - 최종 응답 JSON은 연동에 필요한 **5개 필드(`session_id`, `status`, `product_name`, `product_category`, `ingredients`)** 만 간결하게 반환합니다.

---

## 3. 실행 및 테스트 방법

```bash
# 1) 의존성 설치
pip install -r requirements.txt

# 2) Redis & Celery 워커 실행
redis-server
celery -A app.celery_app.celery_app worker --loglevel=info --pool=solo

# 3) FastAPI 서버 실행 (로컬 단독 테스트 시 VISION_DEV_NO_AUTH=1)
VISION_DEV_NO_AUTH=1 uvicorn app.main:app --host 127.0.0.1 --port 8100 --reload

# 4) 자동 테스트 실행
pytest
```

---

## 4. 메모리·속도 설정 (devlog #66)

Paddle 추론 엔진은 **새 입력 크기마다 메모리를 잡고 돌려주지 않습니다.** 페이지·줄마다 크기가 다르면 분석할수록 워커 메모리가 계단식으로 오르고, 줄이 많은 페이지 한 장으로 OOM이 납니다(측정: 1280×2600 한 장에 350MiB → 6.7GiB → 강제 종료). 그래서 입력 크기를 고정합니다.

| 설정 (환경변수) | 기본값 | 의미 |
| --- | --- | --- |
| `OCR_CANVAS_WIDTH` × `OCR_CANVAS_HEIGHT` | 1920 × 1600 | 글자 검출 입력을 항상 이 캔버스로 고정(작은 ROI는 동일 캔버스 안에서 최대 1.8배 확대) |
| `REC_WIDTH_RATIOS` | `8,20` | 글자 인식 입력 폭을 48px×8=384px 또는 48px×20=960px 두 가지로 고정 |
| `REC_BATCH_NUM` | 1 | 배치 크기를 1로 고정 |
| `WORKER_MAX_MEMORY_PER_CHILD_KB` | 1500000 | Celery 자식 프로세스 메모리 상한 초과 시 안전 교체 |

측정(89줄 페이지): 가변 폭 28.6초·6.9GiB → `8,20` 13.2초·0.70GiB, 결과 일치율 94~97%.
