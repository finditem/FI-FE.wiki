## 런타임 & 프레임워크

- Next.js 15.5.2
- Ract 19.1.0 / React-DOM 19.1.0
- TypeScript 5.x

## 상태 관리 & 데이터

- Zustand 5.x - 전역 상태 관리
- @tanstack/react-query 5.85.x - 서버 상태/캐싱, 비동기 요청 관리
  - react-query-devtools 포함
- Axios 1.12.x - HTTP 클라이언트

## 폼 & 검증

- react-hook-form 7.62.x - 선언적 폼 상태
- Zod 4.1.x - 스키마 기반 검증

## 스타일 & UI 유틸

- Tailwind CSS 3.4.x
- tailwind-merge 3.3.x — className 충돌 병합
- clsx 2.1.x — 조건부 클래스 합성
- Framer Motion 12.23.x — 모션/애니메이션
- @svgr/webpack 8.x — SVG → React 컴포넌트 변환

## 문서화 & 디자인 리뷰

- Storybook 9.1.x — 컴포넌트 카탈로그
  - 애드온: @storybook/addon-a11y, @storybook/addon-docs
  - @storybook/nextjs 프리셋 사용
- Chromatic 13.1.x — 시각 회귀 테스트/호스팅
  - 스크립트에 --project-token 설정

## 테스트

- Jest 29.7.x & jest-environment-jsdom — 유닛 테스트
- @testing-library/react / jest-dom / user-event — 접근성 중심 렌더/인터랙션 테스트
- Playwright 1.55.x — E2E 테스트(브라우저 자동화)

## 빌드 & 도구

- PostCSS 8.5.x, autoprefixer 10.4.x
- ESLint
- Prettier 2.8.x — 코드 포맷
- Husky 9.x + lint-staged 16.x — 커밋 훅 & 변경 파일 포맷팅