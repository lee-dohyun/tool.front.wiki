# 도구 구성 · 정적 구조

## 1. 디렉터리 구조 (`site/`)

| 경로 | 역할 |
|---|---|
| `site/index.html` | 메인 인덱스 페이지 (`내부 도구` + 외부 서비스/콘솔 카드 그리드, `noindex, nofollow`) |
| `site/qr/index.html` | QR 코드 생성기 화면 |
| `site/assets/style.css` | 공통 색상/타이포 토큰 및 레이아웃 (자체 정의) |
| `site/assets/qr.css`, `site/assets/qr.js` | QR 생성기 스타일 및 로직 |
| `site/assets/vendor/qrcode.js` | QR 인코더 사본 (MIT, 직접 수정 금지) |
| `nginx.conf` | 정적 파일 서빙 설정 |

---

## 2. 제공 도구 및 인덱스 링크 (`site/index.html`)

- **내부 도구**: `/qr/` (QR 코드 생성기)
- **연결 서비스 · 콘솔**:
  - 문서/시각화: `storybook.posselect.com`, `architecture.posselect.com`, `shell.posselect.com`
  - 쇼핑몰 프론트: `home.posselect.com`, `product.posselect.com`, `customer.posselect.com`, `admin.posselect.com`
  - 운영 콘솔: `monitoring.posselect.com` (Grafana), `keycloak.posselect.com`, `minio.posselect.com`
  - 프로젝트: GitHub Project #2, 저장소 목록
- *(참고: 인덱스 카드는 링크 모음일 뿐이며 각 서비스 접근 권한은 해당 서비스가 자체 검증합니다.)*

---

## 3. 브랜드 로고 및 새 도구 추가 규칙

1. **브랜드 워드마크**: CSS 조판(`<span>PosSelect</span>` 등)을 쓰지 않고 반드시 정식 CDN 이미지를 사용합니다:
   `https://image.posselect.com/cdn/logos/posselect-logo-hires-no-r.webp` (`class="brand-mark"`).
2. **새 도구 추가**:
   - `site/<도구이름>/index.html` 생성
   - `site/index.html` 의 `내부 도구` 그리드에 카드 추가 및 `<span class="count">` 수량 갱신
   - 자산 참조는 하위 경로 깨짐을 막기 위해 반드시 절대 경로(`/assets/...`) 사용
