# Woorizip

Woorizip은 코리빙 하우스 사용자를 위한 공유주거 플랫폼입니다. 매물 탐색, AI 상담, 투어 신청, 계약, 커뮤니티, 공용시설 예약 기능을 하나의 서비스 흐름으로 연결하는 것을 목표로 개발했습니다. 프로젝트는 React 프론트엔드, Spring Boot 백엔드, FastAPI 기반 AI 서버로 분리되어 있습니다.

## 아키텍처

```mermaid
flowchart LR
    User["사용자 브라우저"] --> Frontend["React Frontend\nfrontend_workspace"]
    Frontend --> Backend["Spring Boot API\nbackend_workspace"]
    Backend --> MySQL["MySQL"]
    Backend --> FastAPI["FastAPI AI Server\nai_server_new"]
    FastAPI --> Qdrant["Qdrant Vector DB"]
    FastAPI --> LLM["LLM / Agent Providers"]
    FastAPI --> STT["STT / TTS Providers"]
    Backend --> Storage["Upload / Contract File Storage"]
    Frontend --> S3["AWS S3 + CloudFront"]
    Backend --> EC2Spring["AWS EC2 Spring"]
    FastAPI --> EC2FastAPI["AWS EC2 FastAPI"]
```

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 18, JavaScript, React Router, Axios, Reactstrap, TipTap |
| Backend | Java 21, Spring Boot 3.5, Spring Security, OAuth2 Client, JWT, JPA, QueryDSL, Gradle |
| AI Server | Python, FastAPI, LangGraph, Groq/OpenAI 호환 Agent Client, STT/TTS, OCR/Vision 모듈 |
| Database / Vector Store | MySQL, Qdrant |
| Deploy | GitHub Actions, AWS S3, CloudFront, EC2, SSM, RDS 호환 MySQL |

## 프로젝트 구조

```text
woorizip_project
|-- frontend_workspace   # React 클라이언트
|-- backend_workspace    # Spring Boot API 서버
|-- ai_server_new        # FastAPI AI 서버
`-- .github              # CI/CD 워크플로우와 배포 스크립트
```

## 주요 기능

- 회원가입, 로그인, 소셜 로그인, 아이디/비밀번호 찾기, JWT 인증
- 방/건물 검색, 등록, 상세 조회, 찜, 리뷰 기반 탐색
- 프론트엔드 채팅 UI, Spring Boot, FastAPI를 연결한 AI 챗봇
- 채팅으로 방문 일정과 사용자 정보를 수집하는 AI 투어 신청 워크플로
- STT/TTS 기반 음성 접근성 및 페이지 요약 기능
- 공지사항, 정보 게시판, 이벤트, Q&A, AI 게시글 요약
- 코리빙 공용시설 및 예약 관리
- 계약 및 결제 관련 워크플로
- 프론트엔드, 백엔드, AI 서버 분리 배포 파이프라인

## 로컬 실행 방법

### 1. Backend

필수 환경:

- Java 21
- MySQL

```bash
cd backend_workspace
./gradlew bootRun
```

백엔드는 데이터베이스, JWT, OAuth, 결제, AI 연동 값을 환경변수로 사용합니다. 필요한 변수명은 `backend_workspace/src/main/resources/application.properties`에서 확인할 수 있습니다.

주요 환경변수 예시:

```bash
DB_USERNAME=root
DB_PASSWORD=your_db_password
JWT_SECRET=your_jwt_secret
KAKAO_REST_API_KEY=your_kakao_key
KAKAOMAP_REST_API_KEY=your_kakaomap_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
KAKAO_CLIENT_SECRET=your_kakao_client_secret
AI_AGENT_API_KEY=your_ai_agent_api_key
```

### 2. Frontend

필수 환경:

- Node.js 20 이상
- npm

```bash
cd frontend_workspace
npm install
npm start
```

선택 환경변수:

```bash
REACT_APP_API_BASE_URL=http://localhost:8080
REACT_APP_AI_BASE_URL=http://localhost:8080
REACT_APP_KAKAO_MAP_KEY=your_kakao_map_key
REACT_APP_TOSS_CLIENT_KEY=your_toss_client_key
```

### 3. AI Server

필수 환경:

- Python 3.11 이상
- pip

```bash
cd ai_server_new
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Windows PowerShell:

```powershell
cd ai_server_new
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

주요 환경변수 예시:

```bash
APP_API_KEY=local-dev-key
GROQ_API_KEY=your_groq_key
QDRANT_URL=your_qdrant_url
QDRANT_APIKEY=your_qdrant_api_key
SPRING_BASE_URL=http://localhost:8080
SPRING_INTERNAL_API_KEY=local-dev-key
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
```

일부 AI Vision 기능은 GroundingDINO 가중치와 같은 추가 모델 파일이 필요합니다. 자세한 내용은 `ai_server_new/requirements.txt`의 주석을 참고하세요.

## 배포

각 워크스페이스는 GitHub Actions를 통해 독립적으로 배포됩니다.

| Workflow | 대상 |
| --- | --- |
| `.github/workflows/frontend-deploy.yml` | React 빌드 후 AWS S3 업로드 및 CloudFront 무효화 |
| `.github/workflows/spring-deploy.yml` | Spring Boot JAR 업로드 후 AWS SSM으로 EC2 재시작 |
| `.github/workflows/fastapi-deploy.yml` | FastAPI ZIP 파일 업로드 후 AWS SSM으로 EC2 재시작 |

운영 환경의 민감 정보와 배포 설정은 GitHub Actions Secrets와 AWS SSM Parameter Store를 통해 관리합니다.

## 브랜치 전략

- `main`: 운영/기본 브랜치
- `develop`: 기능 통합 브랜치
- `feature/*` 및 팀원별 브랜치: 기능 개발 및 협업 브랜치

## 팀원별 개인기여

### 심재상

- 백엔드와 AI 서버를 연결하는 방 검색/요약 도메인을 담당하며, 일반 CRUD 데이터를 실제 AI 검색과 요약 결과로 활용할 수 있는 서비스 흐름을 설계했습니다.
- 정형 필터로 표현하기 어려운 사용자 요구를 처리하기 위해 Qdrant 기반 자연어 RAG 검색을 구현하고, 검색 결과를 MySQL의 실제 방 데이터와 재매핑해 서비스 응답의 정합성을 확보했습니다.
- 리뷰, 이미지, 기본 정보를 순차적으로 처리하는 방 종합 요약 파이프라인을 구성해 사용자가 여러 정보를 직접 비교해야 하는 탐색 부담을 줄였습니다.
- 데이터 변경 시 즉시 AI를 호출하지 않고 상태값과 스케줄러 기반으로 후속 처리를 분리해 중복 호출, 비용 증가, 장애 전파 가능성을 줄였습니다.
- 프롬프트 가드레일과 출력 조건을 적용해 요약 결과의 과장, 임의 추론, 불필요한 장문 응답을 개선했습니다.
- 방/주택 등록, 수정, 삭제, 상세 조회, 검색 화면과 API를 함께 구현하며 프론트엔드와 백엔드 연동 경험을 쌓았습니다.

### 강우민

- 인증, 투어, 계약, 배포 영역을 담당하며 사용자가 가입부터 신청, 계약까지 이어지는 핵심 전환 흐름을 안정적으로 사용할 수 있도록 구현했습니다.
- JWT/OAuth2 기반 인증과 사용자 정보 관리 기능을 구축해 역할별 접근 제어와 로그인 이후의 서비스 이용 흐름을 정리했습니다.
- 투어 신청과 전자계약 기능을 연계해 사용자의 관심이 실제 방문 신청과 계약 단계로 이어지는 업무 프로세스를 구현했습니다.
- 투어 신청 AI 에이전트와 Spring Boot API를 연결하고 세션 정보를 보존하도록 개선해 대화형 신청 과정의 실패 원인을 추적하고 정상 처리율을 높였습니다.
- React 공통 레이아웃, 마이페이지, 투어/계약 화면을 구현해 사용자 중심의 주요 화면 흐름을 완성했습니다.
- GitHub Actions와 AWS 기반 배포 자동화를 구성해 프론트엔드, 백엔드, AI 서버를 분리 운영할 수 있는 배포 환경을 마련했습니다.

### 박주성

- 게시판과 AI 요약/추천 영역을 담당하며 사용자가 공지, 정책, 이벤트, 문의 정보를 빠르게 탐색할 수 있는 정보 제공 흐름을 구현했습니다.
- 공지사항, 정책/정보, 이벤트, Q&A 게시판의 CRUD와 작성/목록/상세 화면을 구성해 운영자가 콘텐츠를 관리하고 사용자가 필요한 정보를 확인할 수 있도록 했습니다.
- 게시글 본문과 첨부파일을 함께 처리하는 AI 요약 기능을 구현해 긴 공지나 문서형 안내의 핵심 내용을 빠르게 파악할 수 있도록 개선했습니다.
- AI 요약 연동 과정에서 Raw Body 로그를 줄이고 Timeout과 예외 처리를 분리해 민감 정보 노출 위험과 장시간 대기 문제를 완화했습니다.
- 방 추천 에이전트와 AI Assistant UI를 연동해 사용자의 조건 입력이 추천 결과로 이어지는 대화형 탐색 경험을 구현했습니다.
- 공통 편의 기능 네비게이션과 주요 화면 컴포넌트를 정리해 서비스 전반의 접근성과 사용성을 높였습니다.

### 이서윤

- 공용시설과 예약 도메인을 담당하며 입주 후 생활 편의 기능을 실제 예약 가능한 업무 흐름으로 구현했습니다.
- 공용시설 카테고리, 시설 등록/수정/조회, 이미지 관리 기능을 구축해 관리자가 시설 정보를 체계적으로 운영할 수 있도록 했습니다.
- 예약 등록, 목록 조회, 상세 확인, 상태 관리 기능을 구현하고 캘린더 기반 UI를 제공해 사용자가 예약 가능 시간을 직관적으로 확인할 수 있도록 했습니다.
- 공용시설 예약 AI 에이전트와 예약 가능 여부 검증 로직을 연결해 자연어 요청이 실제 예약 데이터와 충돌하지 않도록 처리했습니다.
- 시설 선택 버튼 목록과 단계별 입력 흐름을 제공해 대화형 예약 과정에서 발생할 수 있는 오인식과 누락 입력을 줄였습니다.
- 프론트엔드 화면, 백엔드 API, AI 서버 연동을 함께 다루며 생활 편의 도메인의 전체 흐름을 완성했습니다.
