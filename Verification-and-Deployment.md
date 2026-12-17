# 검증 · 배포 가이드

## 1. 검증 스크립트 (`scripts/verify.sh` · `npm test`)

`tool.front` 의 `npm` / `node_modules` (`jsqr`) 는 **개발·회귀 테스트 전용**이며 Docker 런타임 이미지에는 포함되지 않습니다.

```bash
# QR 생성 -> jsqr 디코딩 왕복 테스트
npm test

# 전체 push 검증 (로컬 참조 + 로고 규격 + QR 왕복 + 공통 체크)
bash scripts/verify.sh
```

| 검증 항목 | 스크립트 | 검사 내용 |
|---|---|---|
| 로컬 링크 무결성 | `scripts/verify.d/10-links.sh` -> `check-links.mjs` | HTML 내 로컬 자산/경로 참조 오타 및 누락 파일 검사 |
| 브랜드 로고 규격 | `scripts/verify.d/20-brand-logo.sh` -> `check-brand-logo.mjs` | `brand-mark` 가 정식 CDN 로고 `<img>` 인지 검증 |
| QR 왕복 테스트 | `scripts/test/qr-roundtrip.mjs` | `qrcode.js` 로 생성한 QR 을 `jsqr` 로 실제 디코딩 검증 |

---

## 2. CI/CD

- `main` push 시 `.github/workflows/ci.yml` 이 Docker 이미지(`nginx:alpine` + `site/` + `nginx.conf`)를 빌드·푸시하고, self-hosted runner(`k3s-home`)가 `posselect-tool` Deployment 를 프로덕션 반영합니다.
- `gateway` 의 `posselect-tool` 라우트는 공개 호스트이므로 인증 없이 접근 가능합니다.
