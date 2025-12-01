# Contributing to Prtc-1

프로젝트에 기여해주셔서 감사합니다! 이 문서는 프로젝트에 기여하는 방법을 안내합니다.

## 📋 목차
- [시작하기](#시작하기)
- [개발 환경 설정](#개발-환경-설정)
- [브랜치 전략](#브랜치-전략)
- [커밋 컨벤션](#커밋-컨벤션)
- [Pull Request 프로세스](#pull-request-프로세스)
- [코드 스타일](#코드-스타일)

## 🚀 시작하기

### 1. 저장소 Fork 및 Clone
```bash
# Fork 후 클론
git clone https://github.com/YOUR_USERNAME/Prtc-1.git
cd Prtc-1

# Upstream 추가
git remote add upstream https://github.com/ORIGINAL_OWNER/Prtc-1.git
```

### 2. 의존성 설치
```bash
npm install
```

## 💻 개발 환경 설정

### 필수 요구사항
- Node.js v22.17.0 이상
- npm 10.9.2 이상
- TypeScript 5.x

### 개발 도구
- **Prettier**: 코드 포맷팅
- **ESLint**: 코드 린팅
- **tsx**: TypeScript 실행

## 🌿 브랜치 전략

### 브랜치 네이밍 규칙
- `feature/기능명` - 새로운 기능 개발
- `fix/버그명` - 버그 수정
- `docs/문서명` - 문서 작업
- `refactor/작업명` - 리팩토링
- `test/테스트명` - 테스트 추가/수정
- `chore/작업명` - 기타 작업

### 예시
```bash
git checkout -b feature/add-login-page
git checkout -b fix/header-alignment
git checkout -b docs/update-readme
```

## 📝 커밋 컨벤션

### 커밋 메시지 형식
```
<type>: <subject>

<body>

<footer>
```

### Type 종류
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅, 세미콜론 누락 등
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드 추가/수정
- `chore`: 빌드 업무, 패키지 매니저 설정 등
- `perf`: 성능 개선
- `ci`: CI/CD 설정 변경

### 예시
```bash
feat: Add user authentication feature

- Implement JWT token-based authentication
- Add login and signup pages
- Create auth middleware for protected routes

Closes #123
```

## 🔄 Pull Request 프로세스

### 1. 최신 코드 동기화
```bash
git fetch upstream
git checkout main
git merge upstream/main
```

### 2. 새 브랜치 생성
```bash
git checkout -b feature/your-feature-name
```

### 3. 변경사항 작업 및 커밋
```bash
# 코드 작성 및 테스트
npm run lint
npm run format

# 커밋
git add .
git commit -m "feat: Add your feature"
```

### 4. Push 및 PR 생성
```bash
git push origin feature/your-feature-name
```

GitHub에서 Pull Request를 생성하고 템플릿에 맞춰 작성해주세요.

### PR 체크리스트
- [ ] 코드가 정상적으로 동작하는지 확인
- [ ] Prettier로 코드 포맷팅 적용
- [ ] ESLint 규칙 준수
- [ ] 커밋 메시지가 컨벤션을 따름
- [ ] 관련 문서 업데이트
- [ ] 테스트 통과 (있는 경우)

## 🎨 코드 스타일

### Prettier 설정
프로젝트는 Prettier를 사용합니다.

```bash
# 포맷팅 적용
npx prettier --write .

# 포맷팅 체크
npx prettier --check .
```

### TypeScript 스타일
- **작은따옴표** 사용 (`singleQuote: true`)
- **세미콜론 제거** (`semi: false`)
- 들여쓰기: 2 스페이스

### 예시
```typescript
// 좋은 예
const greeting = 'Hello, World!'
const sum = (a: number, b: number) => a + b

// 나쁜 예
const greeting = "Hello, World!";
const sum = (a: number, b: number) => a + b;
```

## 🐛 버그 리포트

버그를 발견하셨나요? [Bug Report 템플릿](.github/ISSUE_TEMPLATE/bug_report.md)을 사용해 이슈를 생성해주세요.

## 💡 기능 제안

새로운 기능을 제안하고 싶으신가요? [Feature Request 템플릿](.github/ISSUE_TEMPLATE/feature_request.md)을 사용해주세요.

## ❓ 질문이 있으신가요?

궁금한 점이 있다면 Issue를 생성해주세요!

## 📜 라이선스

이 프로젝트에 기여함으로써, 당신의 기여가 프로젝트와 동일한 라이선스 하에 있음에 동의합니다.

---

다시 한번 기여해주셔서 감사합니다! 🙏
