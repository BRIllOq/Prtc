# Commit Convention

이 프로젝트는 명확한 커밋 히스토리를 위해 [Conventional Commits](https://www.conventionalcommits.org/) 규칙을 따릅니다.

## 📝 커밋 메시지 형식

```
<type>: <subject>

<body>

<footer>
```

### 구성 요소

#### 1. Type (필수)
커밋의 종류를 나타냅니다.

| Type | 설명 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | `feat: Add user login feature` |
| `fix` | 버그 수정 | `fix: Fix header alignment issue` |
| `docs` | 문서 수정 | `docs: Update README installation guide` |
| `style` | 코드 포맷팅, 세미콜론 등 | `style: Apply Prettier formatting` |
| `refactor` | 코드 리팩토링 | `refactor: Simplify auth logic` |
| `test` | 테스트 추가/수정 | `test: Add unit tests for login` |
| `chore` | 빌드, 패키지 관리 등 | `chore: Update dependencies` |
| `perf` | 성능 개선 | `perf: Optimize image loading` |
| `ci` | CI/CD 설정 | `ci: Add GitHub Actions workflow` |

#### 2. Subject (필수)
- 50자 이내로 작성
- 명령형으로 작성 (Add, Fix, Update 등)
- 첫 글자는 대문자
- 마침표를 찍지 않음

#### 3. Body (선택)
- 상세한 변경 내용 설명
- 왜 변경했는지 (What, Why)
- 72자마다 줄바꿈

#### 4. Footer (선택)
- Breaking changes
- Issue 참조

## ✅ 좋은 커밋 메시지 예시

### 간단한 커밋
```bash
feat: Add TypeScript compiler configuration
```

### 상세한 커밋
```bash
feat: Add user authentication system

- Implement JWT token-based authentication
- Create login and signup pages
- Add auth middleware for protected routes
- Set up session management

This feature allows users to securely log in and access protected resources.

Closes #123
```

### 버그 수정
```bash
fix: Resolve header alignment on mobile devices

The header was misaligned on screens smaller than 768px.
Applied flexbox to maintain proper spacing across all screen sizes.

Fixes #456
```

### 문서 업데이트
```bash
docs: Update installation instructions in README

- Add Node.js version requirement
- Include npm install command
- Add troubleshooting section
```

### Breaking Change
```bash
feat!: Change API response format

BREAKING CHANGE: API now returns data in { data, error } format
instead of direct response. Update all API calls accordingly.

Migration guide: See MIGRATION.md

Closes #789
```

## ❌ 나쁜 커밋 메시지 예시

```bash
# Too vague
Update files

# No type
Added login feature

# Not imperative
Added user authentication

# Too long subject
feat: Add a new user authentication system with JWT tokens and session management for secure login

# Multiple changes in one commit
feat: Add login page and fix header bug and update docs
```

## 🔧 실전 팁

### 1. 하나의 커밋에 하나의 목적
```bash
# 좋은 예
git commit -m "feat: Add login form"
git commit -m "style: Apply Prettier to login component"

# 나쁜 예
git commit -m "feat: Add login form and apply formatting and fix bug"
```

### 2. 작업 단위로 커밋하기
작은 단위로 자주 커밋하는 것이 좋습니다.

### 3. 커밋 전 확인사항
```bash
# 변경사항 확인
git diff

# Staged 파일 확인
git status

# Lint 및 Format 적용
npm run lint
npx prettier --write .

# 커밋
git commit -m "feat: Add your feature"
```

## 📚 더 알아보기

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Angular Commit Guidelines](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit)
- [Semantic Versioning](https://semver.org/)

## 🤖 자동화 도구 (선택)

### Commitlint (추천)
커밋 메시지를 자동으로 검증합니다.

```bash
# 설치
npm install --save-dev @commitlint/cli @commitlint/config-conventional

# 설정 파일 생성
echo "module.exports = {extends: ['@commitlint/config-conventional']}" > commitlint.config.js
```

### Commitizen (추천)
대화형으로 커밋 메시지를 작성할 수 있습니다.

```bash
# 설치
npm install --save-dev commitizen

# 사용
npx cz
```

---

커밋 컨벤션을 따라주셔서 감사합니다! 🙏
