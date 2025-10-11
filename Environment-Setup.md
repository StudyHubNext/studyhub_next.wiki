## 개발 환경 세팅 (Development Environment Setup)

이 문서는 프로젝트 개발 환경을 설정하는 방법을 설명합니다.
새로 팀에 합류한 사람도 이 문서만 보면 바로 개발 환경을 구축하고 실행할 수 있도록 작성되었습니다.

<br>

## 1️⃣ 사전 준비 (Prerequisites)

프로젝트 실행 전에 아래 도구들이 설치되어 있어야 합니다.

Node.js: v18 이상

npm: v9 이상 (또는 yarn)

Git

IDE: Visual Studio Code (권장)

💡 Node 버전이 다르면 패키지 설치 시 에러가 날 수 있으니 nvm을 이용해 버전 통일을 권장합니다.

<br>

## 2️⃣ 설치 단계 (Installation)

```# 1. 프로젝트 클론
git clone https://github.com/StudyHubNext/studyhub_next

# 2. 프로젝트 폴더로 이동
cd studyhub_next

# 3. 패키지 설치
npm install
```

<br>

## 3️⃣ 환경 변수 설정 (Environment Variables)

.env 파일을 루트 디렉토리에 생성하고 아래와 같이 입력합니다.
(서버 주소나 API 키 등 실제 값은 팀 슬랙/노션에서 확인)

VITE_API_BASE_URL=https://api.example.com

<br>

## 4️⃣ 개발 서버 실행 (Run the App)
npm run dev

기본 실행 주소: http://localhost:5173/

💡 만약 백엔드 서버 없이 테스트해야 할 경우,
npm run mock 명령어를 사용해 MSW(Mock Service Worker) 환경에서 실행할 수 있습니다.

<br>

## 5️⃣ 선택 사항 (Optional Settings)

코드 포매터 / 린트 설정: Prettier, ESLint 자동 적용

Git Hook 관리: Husky를 통해 커밋 시 lint 자동 검사

MSW Mock 서버: API 없이도 로컬 개발 가능

웹폰트 최적화: 서브셋 폰트 적용으로 로딩 개선

<br>

### 요약

개발 환경 세팅 문서는 모든 팀원이 동일한 환경에서 작업할 수 있도록 Node 버전, 설치 과정, 환경 변수, 실행 명령어를 명확히 정리했습니다.
백엔드 API가 없어도 MSW를 활용해 독립적인 개발이 가능하도록 구성되었습니다.