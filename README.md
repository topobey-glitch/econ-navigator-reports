# econ-navigator-reports

**경제 네비게이터 · Econ Navigator (@econ_navigator)** 공개 리포트 저장소입니다.
매일 아침 1분, 간밤 미국 증시와 투자 전략을 고화질 A4 PDF 리포트로 정리합니다.

## 공개 URL (GitHub Pages)

| 리포트 | PDF 직링크 | 웹 페이지 |
|---|---|---|
| 리포트 허브 | — | https://topobey-glitch.github.io/econ-navigator-reports/ |
| 2026-12-18 간밤 미국 증시 | https://topobey-glitch.github.io/econ-navigator-reports/reports/2026-12-18/report.pdf | https://topobey-glitch.github.io/econ-navigator-reports/reports/2026-12-18/ |
| 라오어 무한매수법 1분 가이드 | https://topobey-glitch.github.io/econ-navigator-reports/reports/infinite-buy/guide.pdf | https://topobey-glitch.github.io/econ-navigator-reports/reports/infinite-buy/ |
| AI 투자 자동화 리포트 (AI 비서 + 토스증권) | https://topobey-glitch.github.io/econ-navigator-reports/reports/toss-ai-automation/guide.pdf | — |
| 섀넌의 도깨비 × 켈리 리포트 (SOXL 37% : 현금 63%) | https://topobey-glitch.github.io/econ-navigator-reports/reports/shannon-kelly/guide.pdf | — |

## 구성

- `index.html` — 모바일 PDF 목차 허브 (최신 리포트 카드 + PDF 열기 버튼 + 채널 연결 + 일일 리포트 바로가기)
- `daily/` — 일일 미국 증시 HTML 리포트 목록 (최신순 16편, 2026-12-08 ~ 2026-12-25)
- `daily/YYYY-MM-DD/` — 날짜별 일일 리포트 (`index.html` + 차트 PNG 3장, 반응형·다크 네이비 테마)
- `sitemap.xml`, `robots.txt`, `ads.txt` — 검색엔진·AdSense 준비 파일 (ads.txt는 pub ID 발급 후 주석 해제)
- `reports/2026-12-18/` — 12/18 간밤 미국 증시 리포트 (`report.pdf`, `index.html`, 차트 3장)
- `reports/infinite-buy/` — 라오어 무한매수법 1분 가이드 (`guide.pdf`, `index.html`, 차트 3장)
- `reports/toss-ai-automation/` — AI 투자 자동화 리포트 (`guide.pdf`, A4 9쪽 · 차트 4장)
- `reports/shannon-kelly/` — 섀넌의 도깨비 × 켈리 리포트 (`guide.pdf`, A4 8쪽 · 차트 4장 · SOXL 일봉 백테스트)
- `assets/` — 공통 스타일(`style.css`), 일일 리포트 스타일(`daily.css`), A4 인쇄용 스타일(`print.css`), 파비콘(`favicon.svg`)

## 일일 리포트 공개 URL

- 목록: https://topobey-glitch.github.io/econ-navigator-reports/daily/
- 최신(2026-12-25): https://topobey-glitch.github.io/econ-navigator-reports/daily/2026-12-25/
- 예: https://topobey-glitch.github.io/econ-navigator-reports/daily/2026-12-08/

## 새 리포트 추가

1. `reports/YYYY-MM-DD/` 폴더에 `index.html`과 `img/` 차트 3장을 둔다.
2. 브라우저 인쇄(인쇄 → PDF) 또는 Playwright/Chromium으로 A4 PDF를 만들어 같은 폴더에 `report.pdf`로 저장한다. (`print.css`가 헤더·푸터·표지 레이아웃을 담당)
3. `index.html` 허브의 카드 목록에 새 리포트 카드를 추가하고 `main` 브랜치에 푸시한다.

## 고지

이곳의 모든 내용은 정보 제공 목적이며 투자 권유가 아닙니다. 투자 판단의 책임은 본인에게 있습니다.
