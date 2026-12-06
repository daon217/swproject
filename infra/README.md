# 개발환경 구성

일반적인 팀원 실행은 **[개발환경 사용 안내](../docs/LOCAL_DEVELOPMENT.md)**의 `tools/workspace.py`를 사용합니다.

| 구성 | 경로·안내 | 용도 |
| --- | --- | --- |
| 로컬 전체 실행 | [WORKSPACE](../docs/WORKSPACE.md), `workspace/` | 웹·API·작업 큐·개발 어댑터 |
| DB 기반 구성 | [db/README.md](db/README.md) | PostgreSQL 독립 DB 3개·권한·pgvector |
| 카탈로그 API | [API README](../services/api/README.md) | 마이그레이션·적재·가격/URL 변경·조회·벡터 저장/검색 |
| 선택 공용 접속 | [team/README.md](team/README.md) | VPN/SSH 게이트웨이·접근 등록·백업 도구 |
| 선택 NAS 상시 실행 | `maintest`의 `infra/nas` (이 브랜치에는 없음) | Synology Container Manager에서 비전·분석 작업자·추천 실행 |

회원·구독(모의 결제)·고객센터·관리자·분석 작업은 백엔드에 구현되어 있습니다([백엔드 업무](../docs/backend/INDEPENDENT_BACKEND.md)). 실제 결제사 연동과 운영 배포는 범위 밖입니다.
