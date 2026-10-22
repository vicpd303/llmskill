# 웹 페이지 읽기

범용 웹, Bing, Yahoo, RSS.

## 범용 웹 (Jina Reader)

공개된 아무 URL이나 Markdown으로 읽어줌. 인증 불필요.

```bash
# 임의 웹페이지 읽기
curl -s "https://r.jina.ai/URL"

# 예시
curl -s "https://r.jina.ai/https://example.com/article"
curl -s "https://r.jina.ai/https://news.naver.com/article/001/0001234"
curl -s "https://r.jina.ai/https://techcrunch.com/2024/01/01/article"
```

**적용 범위**: 봇 차단 없는 대부분의 공개 웹페이지 읽기 가능.

## Bing

```bash
# Bing 페이지 읽기 (검색결과 링크는 포함 안 됨 — 봇 탐지)
curl -s "https://r.jina.ai/https://www.bing.com/search?q=검색어"
```

> **제한**: Jina로 Bing 검색결과 URL을 추출하는 건 불가능 (Bing 봇 탐지로 네비게이션 UI만 반환).
> 실제 검색결과가 필요하면 Bing Search API 키 발급 권장:
> https://azure.microsoft.com/en-us/services/cognitive-services/bing-web-search-api/
>
> **대안**: Exa로 웹 검색하면 구조화된 결과를 바로 받을 수 있음 → [search.md](search.md) 참고

## Yahoo

```bash
# Yahoo 개별 기사 읽기 (작동함)
curl -s "https://r.jina.ai/https://sports.yahoo.com/nfl/article-url"
curl -s "https://r.jina.ai/https://finance.yahoo.com/news/article-url"

# Yahoo 검색 결과 (콘텐츠는 오나 결과 링크 불완전할 수 있음)
curl -s "https://r.jina.ai/https://search.yahoo.com/search?p=검색어"
```

> **제한**: `news.yahoo.com` 홈은 지역 차단(HTTP 451). 개별 기사 URL 직접 사용 권장.
> 금융 데이터(주가/재무)는 yahoo_finance 채널(yfinance) 사용 → [finance.md](finance.md) 참고

## RSS (feedparser)

```python
python3 -c "
import feedparser
for e in feedparser.parse('FEED_URL').entries[:5]:
    print(f'{e.title} — {e.link}')
"
```

**주요 RSS 피드 예시**:
```
https://feeds.bbci.co.uk/news/rss.xml          # BBC News
https://rss.nytimes.com/services/xml/rss/nyt/HomePage.xml  # NYT
https://news.ycombinator.com/rss               # Hacker News
https://feeds.feedburner.com/TechCrunch        # TechCrunch
```

**적용 범위**: 블로그, 뉴스, 팟캐스트 RSS 피드 구독.

## 선택 가이드

| 용도 | 추천 도구 |
|-----|---------|
| 범용 웹페이지 읽기 | Jina Reader (`curl r.jina.ai/URL`) |
| 웹 검색 (구조화된 결과) | Exa (mcporter) |
| Bing 검색 결과 | Bing Search API 키 필요 |
| Yahoo 개별 기사 | Jina Reader |
| RSS 구독 | feedparser |
