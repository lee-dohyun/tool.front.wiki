# tool.front 위키

`tool.front`는 PosSelect 개발자가 사용하는 **사내 도구·콘솔·문서 인덱스 및 소도구 정적 사이트**입니다(`tool.posselect.com`).

> `tool.leedohyun.com` (구 개인 유틸리티 사이트)과는 같은 `tool` 네임스페이스에 있지만 별개 서비스(`posselect-tool-service`)입니다.

## 핵심 설계 원칙

- **빌드 스텝 없는 순수 정적 HTML/CSS/JS**: `site/` 디렉터리를 `nginx:alpine` 에 그대로 서빙하며 번들러/프레임워크(`Next.js` 등)를 도입하지 않습니다.
- **의존성 격리**: `@posselect/ui` 및 `posselect-shell` 을 의존성으로 붙이지 않고 `site/assets/style.css` 에 스타일을 자체 정의합니다(예외: 브랜드 워드마크는 CDN 이미지 URL 직접 참조).

## 페이지

- [도구 구성 · 정적 구조](Tools-and-Structure) — 인덱스 카드 링크, QR 코드 생성기(`/qr/`), `nginx.conf`, 브랜드 로고 규격
- [검증 · 배포 가이드](Verification-and-Deployment) — `scripts/verify.sh` 결정적 검사(링크·로고·QR 왕복 테스트) 및 CI/CD
