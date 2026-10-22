# 한국 플랫폼

Naver, Kakao/Daum, DCInside — Jina Reader로 Zero Config.

## Naver (네이버)

한국 최대 포털. 뉴스, 블로그, 지식iN, 금융 정보.

```bash
# 네이버 뉴스 읽기
curl -s "https://r.jina.ai/https://news.naver.com/article/001/0001234567"

# 네이버 블로그 포스트 읽기
curl -s "https://r.jina.ai/https://blog.naver.com/username/postid"

# 네이버 지식iN 답변 읽기
curl -s "https://r.jina.ai/https://kin.naver.com/qna/detail.naver?d1id=..."

# 네이버 금융 - 종목 정보
curl -s "https://r.jina.ai/https://finance.naver.com/item/main.nhn?code=005930"

# 네이버 쇼핑 검색결과
curl -s "https://r.jina.ai/https://search.naver.com/search.naver?where=nexearch&query=검색어"
```

### Naver OpenAPI (선택 - 무료 키)

검색 API를 사용하면 뉴스/블로그/카페 검색을 JSON으로 받을 수 있어.

```bash
# 무료 키 발급: https://developers.naver.com/apps/#/register
# 키 설정: agent-reach configure naver-client-id YOUR_CLIENT_ID

# 뉴스 검색 (키 설정 후)
curl -s "https://openapi.naver.com/v1/search/news.json?query=검색어&display=5" \
  -H "X-Naver-Client-Id: YOUR_CLIENT_ID" \
  -H "X-Naver-Client-Secret: YOUR_CLIENT_SECRET"

# 블로그 검색
curl -s "https://openapi.naver.com/v1/search/blog.json?query=검색어&display=5" \
  -H "X-Naver-Client-Id: YOUR_CLIENT_ID" \
  -H "X-Naver-Client-Secret: YOUR_CLIENT_SECRET"
```

> **Jina Reader**는 인증 없이 대부분의 Naver 페이지를 읽을 수 있음.

## Kakao / Daum (카카오/다음)

카카오의 포털 서비스. 뉴스, 금융, 카카오뱅크/페이 공지 등.

```bash
# Daum 뉴스 읽기
curl -s "https://r.jina.ai/https://news.daum.net/article/12345"

# Kakao 공식 블로그
curl -s "https://r.jina.ai/https://kakao.agit.in/post"

# 카카오페이 공지
curl -s "https://r.jina.ai/https://www.kakaopay.com/newsroom"

# 카카오뱅크 공지
curl -s "https://r.jina.ai/https://www.kakaobank.com/news"

# Daum 금융 - 종목 정보
curl -s "https://r.jina.ai/https://finance.daum.net/quotes/A005930"
```

## 한국 주가 정보

```bash
# 네이버 금융으로 삼성전자(005930) 조회
curl -s "https://r.jina.ai/https://finance.naver.com/item/main.nhn?code=005930"

# yfinance로 한국 주식 조회 (종목코드 + .KS 또는 .KQ)
python3 -c "import yfinance as yf; t = yf.Ticker('005930.KS'); print(t.info['currentPrice'])"
# .KS = 코스피, .KQ = 코스닥
```

## DCInside (디시인사이드)

한국 최대 이미지보드/커뮤니티. 갤러리 게시글 읽기, 검색 가능.

```bash
# 게시글 검색
curl -s "https://r.jina.ai/https://search.dcinside.com/post/p/1/q/검색어"

# 특정 갤러리 게시글 읽기
curl -s "https://r.jina.ai/https://gall.dcinside.com/board/view/?id=programming&no=12345"

# 갤러리 목록
curl -s "https://r.jina.ai/https://gall.dcinside.com/board/lists/?id=programming"
```

> **참고**: 갤러리 목록/검색은 `search.dcinside.com` 사용. `www.dcinside.com/search`는 404 반환.

## 선택 가이드

| 용도 | 추천 도구 |
|-----|---------|
| Naver 페이지 읽기 | `curl r.jina.ai` |
| Naver 검색 (API) | Naver OpenAPI (무료 키) |
| Kakao/Daum 페이지 | `curl r.jina.ai` |
| 디시인사이드 검색 | `curl r.jina.ai/search.dcinside.com/...` |
| 한국 주가 | Naver Finance + Jina / yfinance |
