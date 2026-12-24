# 2027 비전보드 — 열람 페이지

2027 비전보드 웹 템플릿의 온라인 열람용 정적 사이트입니다.
열람 링크와 접속 비밀번호는 구매자 안내(사용가이드_README.txt)를 참고해 주세요.

## 3종 합본 세트 (`/`)
- `index.html` — 접속 잠금 화면 (WebCrypto PBKDF2 + AES-256-GCM 복호화)
- `assets/aqua.enc`, `assets/pink.enc`, `assets/mono.enc` — 암호화된 아쿠아스플래시 / 웜핑크 / 블랙&화이트 페이지

## 색상별 단품 (전용 링크 · 전용 비밀번호)
- `aqua/index.html` + `aqua/assets/aqua.enc` — 아쿠아스플래시 단품
- `pink/index.html` + `pink/assets/pink.enc` — 웜핑크 단품
- `mono/index.html` + `mono/assets/mono.enc` — 블랙&화이트 단품

각 단품 페이지는 해당 색상 1가지만 표시하며, 자신의 `.enc` 파일만 복호화합니다.
