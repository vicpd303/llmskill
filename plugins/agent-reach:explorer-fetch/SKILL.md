---
name: explorer-fetch
description: >
  Give your AI agent eyes to see the entire internet.
  Read and search 14+ platforms via CLI, API, curl, and Python.
  Zero config for most channels — just curl r.jina.ai.

  Routing table and quick commands are in this file.
  Detailed docs are in references/*.md.
  Categories: search / social / korean / dev / web / video / finance / tech-news

  Use when user asks to search, read, or fetch content from any supported platform,
  shares a URL, or asks to look something up on the web.
triggers:
  - search: 검색/찾아봐/조사해줘/search/find/알아봐
  - social:
    - Twitter: twitter/트위터/x.com/tweet
    - Reddit: reddit
  - korean:
    - Naver: naver/네이버/뉴스/블로그/지식in
    - Kakao/Daum: kakao/카카오/daum/다음
    - DCInside: dcinside/디시/디시인사이드
  - dev: github/코드/repo/issue/pr/commit
  - web: 웹페이지/링크/기사/url/rss/읽어줘/bing/yahoo
  - video: youtube/유튜브/영상/자막/yt
  - finance: yahoo finance/주가/주식/stock/재무/finance/yfinance/나스닥/코스피
  - tech-news: hackernews/hacker news/hn/ycombinator/테크뉴스
metadata:
  homepage: https://github.com/Panniantong/Agent-Reach
---

# explorer-fetch — 라우터

14개 플랫폼 도구 모음. 사용자 의도에 따라 적합한 분류를 선택하세요.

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

## 빠른 명령어 (Zero Config)

```bash
# ── 범용 웹 읽기 (아무 URL이나 가능) ──
curl -s "https://r.jina.ai/https://example.com/article"

# ── 한국 플랫폼 ──
# Naver 뉴스
curl -s "https://r.jina.ai/https://news.naver.com/article/001/0001234567"
# Naver 검색
curl -s "https://r.jina.ai/https://search.naver.com/search.naver?query=검색어&where=news"
# Daum 뉴스 검색
curl -s "https://r.jina.ai/https://search.daum.net/search?w=news&q=검색어"
# 디시인사이드 게시글 검색
curl -s "https://r.jina.ai/https://search.dcinside.com/post/p/1/q/검색어"

# ── 글로벌 플랫폼 ──
# Hacker News 상위 스토리
curl -s "https://hacker-news.firebaseio.com/v0/topstories.json?limitToFirst=10&orderBy=%22%24key%22"
# HN 특정 스토리
curl -s "https://hacker-news.firebaseio.com/v0/item/ITEM_ID.json"
# HN Algolia 검색
curl -s "https://hn.algolia.com/api/v1/search?query=키워드&tags=story&hitsPerPage=5"

# Exa 웹 검색 (mcporter 필요)
mcporter call 'exa.web_search_exa(query: "query", numResults: 5)'

# GitHub 검색 (gh CLI 필요)
gh search repos "query" --sort stars --limit 10
gh search issues "query" --limit 10

# Twitter 검색 (twitter-cli 필요)
twitter search "query" --limit 10

# Reddit 검색 (rdt-cli 필요)
rdt search "query" --limit 10

# YouTube 자막 (yt-dlp 필요, pip install yt-dlp로 설치됨)
yt-dlp --write-sub --skip-download -o "/tmp/%(id)s" "URL"

# Yahoo Finance 주가 (yfinance 필요: pip install yfinance)
python3 -c "import yfinance as yf; t = yf.Ticker('AAPL'); print(t.info['currentPrice'])"
# 한국 주식
python3 -c "import yfinance as yf; t = yf.Ticker('005930.KS'); print(t.info['currentPrice'])"
```

## 설치 상태 확인

```bash
agent-reach doctor
```

## 플랫폼별 제한 사항

| 플랫폼 | 제한 |
|--------|------|
| Bing | Jina로 페이지 가져오나 검색결과 링크 없음 → Bing API 키 필요 |
| Yahoo News 홈 | 지역 제한 (451) — 개별 기사 URL은 가능 |
| Facebook / Instagram | Meta 봇 차단으로 접근 불가 (미지원) |
| 나무위키 / FMKorea | Cloudflare/자체 봇 차단 (미지원) |
| Reddit | Jina 직접 접근 차단 — rdt-cli 필요 |

## 작업 규칙

**workspace에 파일 생성 금지.** 임시 출력은 `/tmp/`, 영구 데이터는 `~/.agent-reach/`.

## 상세 문서

- [검색](references/search.md) — Exa AI 검색
- [소셜](references/social.md) — Twitter, Reddit
- [한국 플랫폼](references/korean.md) — Naver, Kakao/Daum, DCInside
- [개발](references/dev.md) — GitHub CLI
- [웹](references/web.md) — Jina Reader, Bing, Yahoo, RSS
- [영상](references/video.md) — YouTube
- [금융/테크뉴스](references/finance.md) — Yahoo Finance, Hacker News
