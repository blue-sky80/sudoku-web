# 캐릭터 스도쿠 1000 — 독립 웹(PWA)

필드노트(opennoteworks.com)와 **연동만 하는 별도 독립 웹 게임**입니다.
오픈소스/소스 코드가 아니라 배포용 정적 산출물(단일 HTML + PWA 자산)만 올라 있습니다.

- 라이브: https://sudoku.opennoteworks.com/
- 원래 앱: 「캐릭터 스도쿠 1000」(Pickle 미니앱 `0d1d14e4-874b-4052-85f4-e828313696fc`) v4.0.0
- 문의: contact@opennoteworks.com
- 개인정보처리방침: https://opennoteworks.com/apps/sudoku/privacy/

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 게임 본체(퍼즐 1,000판 데이터 포함) + PWA/SEO/소개 섹션 + v4.0.0 동양 산수 디오라마 UI |
| `assets/` | v4.0.0 배경 아트(WebP): `bg-world` 홈 · `bg-play` 플레이 · `bg-victory` 클리어 축하 |
| `manifest.webmanifest` | PWA 매니페스트(이름·아이콘·standalone) |
| `sw.js` | Service Worker — 오프라인 캐시(HTML·매니페스트·아이콘·배경 아트, `sudoku-web-v4`) |
| `icons/` | 192·512·maskable 512 아이콘 |
| `og-image.png` | SNS/검색 미리보기 이미지(1024×500) |
| `ads.txt` | AdSense 게시자 확인 (커스텀 도메인 연결 후 실효) |
| `CNAME` | GitHub Pages 커스텀 도메인 `sudoku.opennoteworks.com` |
| `robots.txt` · `sitemap.xml` | 검색 엔진 크롤링 허용 및 사이트맵 |

## 보안 · 개인정보

- 진행 상황은 기기 브라우저 `localStorage`에만 저장됩니다. 서버로 보내는 개인정보는 0건입니다.
- 클라우드 설정(`SUDOKU_CLOUD_CONFIG`)은 빈 값(`{}`)이라 로컬 모드로 동작합니다.
- 실명·집 주소·전화번호·서명 키·Android 리소스는 포함되지 않았습니다.

## AdSense 슬롯 켜는 법 (승인 후)

`index.html` 머리의 `window.SUDOKU_ADS` 값을 바꿉니다.

```js
window.SUDOKU_ADS = { enabled: true, client: 'ca-pub-6474545957773014', slot: '광고 단위 ID' };
```

- 슬롯은 소개 섹션 상단(`#adSlotTop`, 게임판·숫자패드·아이템 버튼과 분리) 한 곳뿐입니다.
- 기본값 `enabled: false`에서는 광고 스크립트 요청 0건, 빈 영역 표시 0건입니다.
- `ads.txt`는 `github.io` 하위 경로에서는 효력이 없고, `sudoku.opennoteworks.com` 같은 커스텀 도메인 연결 후 루트에서 실효가 납니다.

## 검색엔진 등록 (사용자 확인 후)

- Google Search Console: https://sudoku.opennoteworks.com/ · 사이트맵 `https://sudoku.opennoteworks.com/sitemap.xml`
- 네이버 서치어드바이저: https://sudoku.opennoteworks.com/ · RSS/사이트맵 `https://sudoku.opennoteworks.com/sitemap.xml`
- Daum 검색등록: https://sudoku.opennoteworks.com/

## 커스텀 도메인(sudoku.opennoteworks.com) — 2026-12-25 연결

1. DNS: `opennoteworks.com` 네임서버가 Cloudflare라서 Cloudflare DNS에 `CNAME` 레코드 1줄 추가 — 이름 `sudoku`, 대상 `blue-sky80.github.io`, Proxy `DNS only`(회색 구름). 기존 루트·www·메일 레코드는 건드리지 않음
2. GitHub `sudoku-web` 저장소 Settings → Pages → Custom domain `sudoku.opennoteworks.com` (저장소 루트 `CNAME` 파일과 같은 값), 인증서 발급 후 `Enforce HTTPS` 켬
3. `index.html`의 canonical·og:url·og:image·JSON-LD, `robots.txt`의 Sitemap, `sitemap.xml`의 loc를 새 주소로 갱신(완료)
