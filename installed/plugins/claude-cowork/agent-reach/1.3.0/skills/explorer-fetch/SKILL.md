---
name: explorer-fetch
description: 일반 웹 도구로 부족한 플랫폼별 원문·자막·구조화 데이터를 CLI나 API로 읽을 때 사용한다. 모든 링크나 일반 검색에 자동
  적용하지 않는다.
metadata:
  homepage: https://github.com/Panniantong/Agent-Reach
---

# Platform Fetch

현재 제공된 검색·커넥터로 요청을 해결할 수 있으면 먼저 사용한다. 플랫폼 전용 추출이 필요할 때만 아래 경로의 실제 설치·인증·현재 인자를 확인한다. 해당 참조만 읽으며 임의 URL 처리 성공을 보장하지 않는다.

## 라우팅 테이블

| 사용자 의도 | 도구 | 상세 문서 |
|------------|------|---------|
| 웹 검색 (전문 AI 검색) | Exa (mcporter) | [references/search.md](references/search.md) |
| Twitter 검색/타임라인 | twitter-cli | [references/social.md](references/social.md) |
| Reddit 검색/서브레딧 | rdt-cli | [references/social.md](references/social.md) |
| Naver 뉴스/블로그/지식iN | Jina Reader + OpenAPI | [references/korean.md](references/korean.md) |
| Kakao/Daum 뉴스/금융 | Jina Reader | [references/korean.md](references/korean.md) |
| 디시인사이드 갤러리/검색 | Jina Reader | [references/korean.md](references/korean.md) |
| GitHub 코드/이슈/PR | gh CLI | [references/dev.md](references/dev.md) |
| 범용 웹페이지/RSS | Jina Reader / feedparser | [references/web.md](references/web.md) |
| Bing 검색 (API 키 권장) | Bing Search API / Jina | [references/web.md](references/web.md) |
| Yahoo 뉴스/스포츠 | Jina Reader (개별 URL) | [references/web.md](references/web.md) |
| YouTube 자막/영상 정보 | yt-dlp | [references/video.md](references/video.md) |
| Yahoo Finance / 주가 | yfinance | [references/finance.md](references/finance.md) |
| Hacker News 테크뉴스 | Firebase API | [references/finance.md](references/finance.md) |


결과 본문·기간·원문 링크를 확인한다. 일시적인 실패를 영구적인 플랫폼 지원 여부로 단정하지 않는다. 임시 출력은 작업별 폴더를 사용하고 사용자가 요청한 파일은 작업 공간에 저장한다. 비공식 공개 엔드포인트와 공식 API를 구분한다.
