# CLAUDE.md - Derna DX Frontend

## Project Snapshot

- Framework: Next.js 15 (App Router)
- Language: TypeScript
- Styling: Tailwind CSS 4 (`@theme` in `app/styles/global.css`)
- Backend/DB: Firebase (Realtime Database)
- Product target: Mobile web app first
- Package manager: npm
- Current key paths:
  - `app/` (layout/page/styles)
  - `modules/` (currently lightweight domain entry points)
  - `.claude/agents/` (custom agent definitions)

## Non-Negotiable Rules for Claude

1. 코드베이스에 존재하지 않는 경로/모듈을 가정하지 않는다.
2. 구현 전 `Glob/Grep`으로 실제 파일 존재를 먼저 확인한다.
3. 외부 문서 참조 시 버전(Next 15, Tailwind 4) 일치 여부를 명시한다.
4. 불확실하면 추측 대신 "확인 필요"로 표시하고 검증 단계를 제안한다.
5. 놀랍거나 혼란스러운 점(설정 충돌, 누락 파일, 규칙 불일치)을 발견하면 반드시 코멘트로 남긴다.
6. 새 라이브러리/도구를 도입했다면 관련 `md` 문서(`CLAUDE.md`, 필요한 에이전트 문서, `README.md`)를 함께 업데이트한다.
7. 모든 UI/UX 결정은 모바일 웹앱 기준을 우선하며, 데스크톱 대응은 확장으로 처리한다.

## Agent Catalog

| Agent               | Model  | Primary Role                         | Best Use Case                                     |
| ------------------- | ------ | ------------------------------------ | ------------------------------------------------- |
| `explore`           | haiku  | Codebase discovery                   | 파일 구조, 호출 흐름, 실제 패턴 확인             |
| `librarian`         | sonnet | External reference research          | 공식 문서/API 변화/실전 사례 조사                |
| `oracle`            | opus   | Architecture and deep analysis       | 구조 결정, 반복 버그 원인 분석, 고난도 리뷰      |
| `planner`           | opus   | Execution planning                   | 구현 단계 분해, 병렬 작업/의존성 정리            |
| `frontend-engineer` | sonnet | Frontend implementation              | UI 컴포넌트, 반응형, Tailwind 기반 구현          |
| `document-writer`   | sonnet | Documentation and guideline curation | CLAUDE.md/가이드 문서/주석 업데이트              |

## Recommended Workflow

1. 탐색: `explore`
2. 외부 레퍼런스 필요 시: `librarian`
3. 복잡도 높음/실패 반복 시: `oracle`
4. 구현이 크면 선행 계획: `planner`
5. UI/프론트 구현: `frontend-engineer`
6. 결과 문서화: `document-writer`

## Quality Gates

- 기본 검증: `npm run lint`
- 배포 전 검증: `npm run build`
- 문서 변경 시: 문서의 기술 스택/경로가 실제 코드와 일치하는지 재확인
- UI 변경 시: 모바일 viewport(예: 360x800, 390x844) 기준 레이아웃/터치 영역/스크롤 동작 점검
