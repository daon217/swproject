# 꿀픽(KkulPick) 백엔드·DB 파트 (소병선)

이 브랜치(`part/소병선-backend`)에는 **소병선이 담당한 백엔드·DB·통합 환경 코드만** 들어 있습니다. 팀 전체 완성본은 [`maintest`](https://github.com/daon217/swproject/tree/maintest) (= `main`) 브랜치입니다.

기준: `maintest` 89b7bd9 (코드는 85fa3bc와 같음, 2026-11-29). 마이그레이션 회원 `member_0007` · 상품 `0016_drop_unused_catalog` · 상담 `support_0002`.

## 이 브랜치에 들어 있는 것

| 영역 | 폴더 | 내용 |
| --- | --- | --- |
| 백엔드 API | `services/api` | 회원·인증(scrypt, SHA-256 세션)·비회원 분석, 분석 접수·결과, 수집 데이터 반영, 모의 구독 결제, 고객센터, 제휴, 관리자, 탈퇴, 벡터 저장·검색 모듈 |
| DB | `services/api/*migrations`, `infra/db` | 독립 PostgreSQL DB 3개(회원 13·상품 18·상담 3 테이블), DB별 소유자·앱 계정, Alembic 마이그레이션 25개 |
| 분석 작업자 | `services/dev_runtime` | 분석 대기열 임대 → 비전·추천 요청 → 결과 저장, 캡처 이미지 정리 |
| 유지보수 | `services/api/kkulpick/maintenance.py` | 1시간마다 보관 기간 정리, 3개 DB 탈퇴 정리(아웃박스) |
| 실행 환경 | `infra/workspace`, `infra/integration`, `infra/ui`, `infra/team`, `tools` | `workspace.py`(init·up·check·seed·backup·doctor 등), Docker Compose 구성, 백업·복원 검사 |
| 자동 검사 | `.github/workflows`, `.ci`, `tests/ui` | GitHub Actions 워크플로, 화면-백엔드 연결 테스트 |
| 문서 | `docs`, `contracts` | 개발환경·백엔드 업무·운영 안내, API 계약 |

## 이 브랜치에 없는 것 (팀원 담당, `maintest`에 있음)

| 담당 | 폴더 |
| --- | --- |
| 이다온 — 비전 AI(OCR) | `kkulpick_vision` |
| 박정우 — 임베딩 작업자·추천 | `services/recommendation` |
| 최준서 — 수집 | `services/collector` |
| 김호진 — 관리자 웹 콘솔 | `apps/web` |
| 서지웅 — 크롬 확장·모바일 앱 | `apps/extension`, `apps/mobile` |
| NAS 배포 구성 | `infra/nas` |

그래서 이 브랜치만으로는 **백엔드와 DB만** 실행됩니다. 분석·추천·수집·화면까지 전체를 실행하려면 `maintest`를 받아 [실행 방법](https://github.com/daon217/swproject/blob/maintest/%EC%8B%A4%ED%96%89%EB%B0%A9%EB%B2%95.md)을 따르세요.

팀원 폴더가 있어야 동작하는 것:
- `tools/workspace.py`의 `full`·`integrated` 범위 (`core`는 DB·API만 띄움)
- 분석 작업자·이미지 정리 이미지(`services/dev_runtime/Dockerfile`이 수집기 의존성을 함께 설치)와 `services/dev_runtime/test_analysis_worker.py`(추천·수집 코드로 연결 검사)
- `tools/check_adapter.py`, CI 워크플로 중 팀 서비스 연결·화면 연결·전체 개발환경

이 브랜치만으로 검증한 결과(2026-12-07): 빈 DB에 마이그레이션 적용(회원 13·상품 18·상담 3 테이블) → API·유지보수 작업자 정상 기동 → 샘플 적재 성공, 백엔드 API 테스트 105개 통과(1개 건너뜀)·샘플 변조 검사 33개 통과.

## 실행 (백엔드·DB만)

[실행 방법](실행방법.md)을 참고하세요.

```powershell
py services/api/dev.py init
py services/api/dev.py up
py services/api/dev.py seed
```

API 문서: http://127.0.0.1:8000/docs

## 문서

| 내용 | 문서 |
| --- | --- |
| 백엔드 구조·처리 흐름·설정 | [백엔드 API README](services/api/README.md) |
| DB 생성·계정·권한 | [DB 도구](infra/db/README.md) |
| 상품 수신·중복 제거·갱신 | [수집 데이터 안내](docs/backend/CATALOG_INGESTION.md) |
| 회원·모의 결제·정리 정책 | [DB 운영](docs/backend/DB_OPERATIONS.md) |
| 상담·관리자·제휴·탈퇴·분석 작업 | [백엔드 업무](docs/backend/INDEPENDENT_BACKEND.md) |
| 백업·복원 검사·장애 진단 | [운영 도구](docs/backend/OPERATIONS.md) |
| 요청·응답 규격 | [API 계약](contracts/README.md) |
| 전체 문서 목록 | [docs/README.md](docs/README.md) |

실제 `.env`, API 키, 비밀번호, DB 백업은 커밋하지 않습니다. 진행 기록과 미해결 문제는 `devlog` 브랜치에 있습니다.
