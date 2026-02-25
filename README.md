# Derna DX Frontend

더나 DX 프론트엔드 애플리케이션

## Tech Stack

- **Framework**: Next.js 15 (App Router, Turbopack)
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS 4 (`@theme` 기반 커스텀 테마)
- **State**: Zustand 5
- **Backend/DB**: Firebase (Realtime Database)
- **Lint/Format**: ESLint 9 + Prettier

## Getting Started

```bash
# 의존성 설치
npm install

# 개발 서버 실행 (port 3000)
npm run dev

# 프로덕션 빌드
npm run build

# 프로덕션 서버 실행
npm start
```

## Project Structure

```
├── app/                    # Next.js App Router
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Home page
│   ├── auth/               # 인증 라우트
│   └── styles/
│       ├── global.css      # Tailwind @theme + 타이포그래피 + 애니메이션
│       └── fonts/          # 로컬 폰트 (Bebas Neue)
├── components/             # 재사용 UI 컴포넌트
│   ├── auth/
│   └── ui/
├── modules/                # 도메인 모듈 진입점
│   ├── auth/
│   └── ui/
├── public/                 # 정적 파일
└── docs/                   # 프로젝트 문서
```

### Path Aliases

| Alias              | Path             |
| ------------------ | ---------------- |
| `@/*`              | `./*`            |
| `@/components/*`   | `./components/*` |
| `@/modules/*`      | `./modules/*`    |
| `@/lib/*`          | `./lib/*`        |
| `@/data/*`         | `./data/*`       |
| `@/app/*`          | `./app/*`        |

## Design System

### Colors

| Token           | Value     | Description |
| --------------- | --------- | ----------- |
| `primary`       | `#fff76b` | 메인 노란색 |
| `primary-sub`   | `#ffe564` | 보조 노란색 |
| `red`           | `#ff422d` | 빨간색      |
| `blue`          | `#0086ea` | 파란색      |
| `black`         | `#111111` | 검은색      |
| `white`         | `#ffffff` | 흰색        |

그레이 스케일: `gray-00` ~ `gray-09` (9단계)

### Breakpoints

| Name      | Width    |
| --------- | -------- |
| `mobile`  | 320px    |
| `tablet`  | 768px    |
| `desktop` | 1024px   |
| `pc`      | 1190px   |
| `wide`    | 1900px   |

### Typography

3가지 폰트 패밀리 기반 타이포그래피 시스템:

- **Noto Sans** (KR, JP, SC, TC, VI) — 본문, 제목
- **Bebas Neue Pro Expanded** — 헤드라인, 디스플레이
- **Anton** — 디자인 요소

모바일/PC 각각 display, headline, title, body, label 단계별 클래스 제공:

```
.typography-mobile-display-01
.typography-pc-headline-02
```

### Animations

`slideDown`, `slideUp`, `fadeIn`, `fadeOut`, `shimmer`, `scroll-infinite-*` 등 미리 정의된 애니메이션 사용 가능

## Scripts

| Command          | Description            |
| ---------------- | ---------------------- |
| `npm run dev`    | 개발 서버  |
| `npm run build`  | 프로덕션 빌드          |
| `npm start`      | 프로덕션 서버          |
| `npm run lint`   | ESLint 검사            |
| `npm run lint:fix` | ESLint 자동 수정     |
