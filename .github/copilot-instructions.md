# Copilot Instructions

## Project Overview

TBD

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **Database**: MongoDB + Mongoose
- **Auth**: Google OAuth
- **Testing**: Vitest
- **Package Manager**: Yarn (npm 사용 금지)

## Project Structure (App Router)

TBD

## Key Conventions

### App Router 패턴
- 모든 페이지는 `src/app/` 디렉토리에 위치
- Server Components를 기본으로 사용, 클라이언트 로직 필요 시 `"use client"` 명시
- API Routes는 `src/app/api/` 하위에 `route.ts` 파일로 생성

### Tailwind CSS
- 유틸리티 클래스 우선 사용, 커스텀 CSS 최소화
- `globals.css`에 Tailwind directives (`@tailwind base/components/utilities`) 포함

### Zustand (State Management)
- Store는 `src/store/` 디렉토리에 위치
- 파일명: `use[StoreName]Store.ts` (예: `useAuthStore.ts`)
- 클라이언트 컴포넌트에서만 사용

### Mongoose (MongoDB ODM)
- Model은 `src/models/` 디렉토리에 위치
- 파일명: PascalCase (`User.ts`, `SocialAccount.ts`)
- Schema 정의 시 TypeScript 인터페이스 함께 정의

### Testing (Vitest)
- 테스트 파일: `*.test.ts` 또는 `*.test.tsx`
- 테스트 실행: `yarn test`