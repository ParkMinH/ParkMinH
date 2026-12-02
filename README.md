# 박민혁 · 백엔드 개발자

**틀리면 안 되는 숫자는 테스트로 확인합니다.** 같은 요청이 다시 와도 송금은 한 번만 되게 했고, 테스트를 1,000개 넘게 썼습니다.<br>
**원인은 짐작하지 않고 기록으로 찾습니다.** 85초마다 끊긴 연결은 패킷 기록으로, 78만 원 틀린 예보는 금액을 나눠 찾았습니다.<br>
**AI는 검증을 통과할 때만 씁니다.** 기준을 통과한 모델만 쓰고, 실패하면 통계 예측으로 대신하게 만들었습니다.

**포트폴리오** — [가로형 PDF](portfolio/portfolio-landscape.pdf) · [세로형 PDF](portfolio/portfolio-portrait.pdf)<br>
**연락** — anjeng321@naver.com

<a href="portfolio/portfolio-landscape.pdf"><img src="portfolio/preview.png" alt="포트폴리오 첫 쪽" width="820"></a>

## 프로젝트

### Grize — SSAFY 자율 프로젝트 최우수상 (1등)

보스로 변신하는 웹 액션 로그라이트 · 2026.10 – 11 · 7명 · 팀장 · 게임 시스템

- TypeScript · Zod로 유물 140개를 데이터로 판정
- Spring Boot 랭킹 검증 · 조작 최소 시간 5초에서 약 34초로
- Python k-NN 이상 탐지 AUC 0.67에서 0.78로

### 잔고예보 — SSAFY 특화 프로젝트 우수상 (2등)

소상공인 30일 잔액 예보 · 2026.08 – 09 · 6명 · 백엔드

- Spring Boot 잔액 예측 엔진 · What-if 8종
- 유일 제약 · 결정적 거래 번호로 중복 송금 0건
- 은행코드 조회 캐시 355ms에서 7ms로 · 테스트 741개

### LAIVE — SSAFY 공통 프로젝트 우수상 (2등)

1인 스트리머 AI 방송 매니저 · 2026.07 – 08 · 6명 · 백엔드

- Python 수집기 · Spring 실시간 분석 · TimescaleDB
- 85초 주기 끊김을 프로토콜 분석으로 제거
- LLM 리포트 60초에서 11초로 · 테스트 242개

## 주요 기술

| 기술                     | 해 본 것                                     |
| ------------------------ | -------------------------------------------- |
| Java · Spring Boot       | 멱등 · 트랜잭션 설계로 중복 송금 0건         |
| PostgreSQL · MySQL       | TimescaleDB 시계열 · 제약으로 중복 저장 차단 |
| JUnit 5 · Testcontainers | 실제 DB로 통합 테스트, 테스트 741개 작성     |
| Redis                    | 멱등 키 · 실행 락 · TTL 상태 관리            |
| TypeScript               | Zod 스키마 기반 유물 엔진 · 시뮬레이터       |
| Python                   | 채팅 수집기 · k-NN 이상 탐지 (scikit-learn)  |
| Docker · Nginx           | Docker Compose로 DB · 서버 실행 환경 구성    |

## 학력 · 교육 · 자격증

- 2026.01 – 2026.12 삼성청년SW·AI아카데미 15기 (수료 예정)
- 2019.03 – 2025.08 전남대학교 컴퓨터정보통신공학과 졸업
- ADsP (2026.08) · SQLD (2026.03) · 정보처리기사 (2025.09)
