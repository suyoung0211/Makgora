# 막고라 (Makgora)

막고라는 뉴스와 커뮤니티 게시글에서 나온 이슈를 읽고 토론하며, 투표로 결과를 예측하는 웹 서비스입니다. 사용자는 포인트를 걸고 예측 투표에 참여하거나 직접 일반 투표를 만들 수 있습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 뉴스와 이슈 | RSS로 수집한 기사를 카테고리별로 확인합니다. Python 서비스는 기사 제목을 다듬고, 기사나 커뮤니티 게시글을 바탕으로 이슈 카드와 투표 질문을 생성합니다. |
| 예측 투표 | 선택지에 포인트를 걸고 결과를 예측합니다. 관리자가 결과를 확정하고 포인트를 정산합니다. |
| 일반 투표 | 사용자가 질문과 선택지를 등록하고, 다른 사용자가 투표와 댓글로 참여합니다. |
| 커뮤니티 | 게시글을 작성하고 이미지나 동영상을 첨부합니다. 게시글과 댓글에 반응을 남길 수 있습니다. |
| 프로필과 포인트 상점 | 랭킹을 확인하고, 포인트로 프로필 꾸미기 아이템을 구매합니다. |
| 계정과 운영 | 이메일 인증과 JWT 인증을 사용합니다. 관리자 화면에서 사용자, 투표, RSS 피드, 상점 상품을 관리합니다. |

## 기술 스택과 구조

| 경로 | 기술 | 역할 |
| --- | --- | --- |
| [frontend](frontend/) | React 19, TypeScript, Vite, Tailwind CSS | 홈, 기사, 투표, 커뮤니티, 랭킹, 상점, 관리자 화면 |
| [backend](backend/) | Java 17, Spring Boot 3.5.7, Spring Security, Spring Data JPA | REST API, 인증, RSS 수집, 투표와 포인트 정산 |
| [generateAiTitle](pythonworker/generateAiTitle/) | Python 3.11, FastAPI, OpenAI API | 수집한 기사 제목 가공 |
| [generateIssueCard](pythonworker/generateIssueCard/) | Python 3.11, Flask, Redis, OpenAI API | 이슈 카드와 투표 질문 및 규칙 생성 |

Spring Boot는 MySQL에 서비스 데이터를 저장하고 Redis를 반응 점수 처리와 AI 작업 연동에 사용합니다. 기사 제목 가공은 FastAPI 서비스에 요청합니다. 이슈 카드 워커는 Redis 작업을 처리하고, 생성한 투표 데이터를 백엔드 API에 전달합니다.

## 로컬 개발

JDK 17, Node.js 20.19 이상인 20.x 또는 22.12 이상, npm, MySQL, Redis가 필요합니다. AI 기능도 실행하려면 Python 3.11과 OpenAI API 키가 필요합니다.

### 백엔드

비어 있는 개발용 MySQL 데이터베이스를 만들고 Redis를 실행합니다. Hibernate가 `ddl-auto=update` 설정으로 엔티티 기반 테이블을 생성하거나 갱신합니다. [DBSQL.sql](DBSQL.sql)은 스키마 참고용입니다. `Users` 정의에 SQL 구문 오류가 있어 초기화 스크립트로 그대로 실행하면 실패합니다.

[application-dev.properties](backend/src/main/resources/application-dev.properties)의 설정을 참고해 실행 환경에서 다음 값을 지정합니다.

| 설정 | 용도 |
| --- | --- |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | 개발용 MySQL 연결 |
| `SPRING_DATA_REDIS_HOST`, `SPRING_DATA_REDIS_PORT`, `SPRING_DATA_REDIS_PASSWORD` | 개발용 Redis 연결 |
| `JWT_SECRET`, `FRONTEND_URLS` | JWT 서명 키와 허용할 프런트엔드 주소 |
| `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD` | 이메일 인증 발송 계정 |
| `AI_TITLE_URL`, `ISSUE_CARD_URL` | 로컬 AI 서비스를 연결할 때의 호출 주소 |

`FRONTEND_URLS`에는 기본 개발 주소인 `http://localhost:5173`을 지정합니다. Windows PowerShell에서 저장소 루트를 기준으로 실행합니다.

```powershell
cd backend
$env:SPRING_PROFILES_ACTIVE = "dev"
.\mvnw.cmd spring-boot:run
```

macOS와 Linux에서는 `backend/`에서 `SPRING_PROFILES_ACTIVE=dev ./mvnw spring-boot:run`을 실행합니다. 기동 후 `http://localhost:8080/health`에서 백엔드 응답을 확인합니다.

### 프런트엔드

별도 터미널에서 저장소 루트를 기준으로 실행합니다.

```shell
cd frontend
npm ci
npm run dev
```

브라우저에서 `http://localhost:5173`을 엽니다. Vite는 상대 경로로 들어온 `/api`와 `/uploads` 요청을 `http://localhost:8080`으로 전달합니다. API 클라이언트의 기본 주소도 `http://localhost:8080`이며, `VITE_API_URL`로 바꿀 수 있습니다.

### AI 서비스

각 서비스 디렉터리에서 별도 Python 가상 환경을 사용하고 `python -m pip install -r requirements.txt`로 의존성을 설치합니다. 두 서비스에 `MYSQL_PUBLIC_URL`과 `OPENAI_API_KEY`를 지정합니다. 이슈 카드 워커에는 `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `BACKEND_VOTE_URL`도 설정합니다.

| 디렉터리 | 실행 명령 | 백엔드 호출 주소 |
| --- | --- | --- |
| `pythonworker/generateAiTitle` | `python generateAiTitle.py` | `AI_TITLE_URL=http://localhost:8000/generate-ai-titles` |
| `pythonworker/generateIssueCard` | `python generateIssueCard.py` | `ISSUE_CARD_URL=http://localhost:5001/trigger/vote` |

배포용 백엔드 환경 변수는 [application-prod.properties](backend/src/main/resources/application-prod.properties)에 정의되어 있습니다.
