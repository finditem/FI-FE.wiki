### 배포

develop 머지 → 스테이징(Preview) 배포 / main 머지 → 프로덕션 배포

### 디자인 토큰 반영

Figma → Style Dictionary → src/tokens/build/tailwind.config.js → FMI-FE PR 자동 생성

### Chromatic 반영

Pull Request Merge → Chromatic 실행(스토리북 UI 리뷰)