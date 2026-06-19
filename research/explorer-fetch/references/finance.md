# 금융 데이터

Yahoo Finance (yfinance), Hacker News, Google Finance.

## Yahoo Finance (yfinance)

미국/글로벌 주식, ETF, 암호화폐, 재무제표 데이터.

### 설치

```bash
# venv 또는 pipx 환경 안에서
pip install yfinance

# 또는 agent-reach optional group으로 설치
pip install "agent-reach[finance]"
```

### 기본 사용법

```python
import yfinance as yf

# 주가 정보
ticker = yf.Ticker("AAPL")
info = ticker.info
print(info["currentPrice"])        # 현재가
print(info["marketCap"])           # 시가총액
print(info["trailingPE"])          # PER
print(info["fiftyTwoWeekHigh"])    # 52주 최고가

# 최근 주가 히스토리
hist = ticker.history(period="1mo")
print(hist.tail())

# 재무제표
print(ticker.financials)           # 손익계산서
print(ticker.balance_sheet)        # 대차대조표
print(ticker.cashflow)             # 현금흐름표

# 뉴스
news = ticker.news
for n in news[:5]:
    print(n["title"], n["link"])

# 배당 정보
print(ticker.dividends)

# 옵션 체인
print(ticker.options)              # 만기일 목록
```

### 주요 티커 예시

```python
# 미국 주요 주식
yf.Ticker("AAPL")    # Apple
yf.Ticker("MSFT")    # Microsoft
yf.Ticker("GOOGL")   # Alphabet
yf.Ticker("AMZN")    # Amazon
yf.Ticker("NVDA")    # NVIDIA
yf.Ticker("TSLA")    # Tesla
yf.Ticker("META")    # Meta

# ETF
yf.Ticker("SPY")     # S&P 500 ETF
yf.Ticker("QQQ")     # NASDAQ 100 ETF
yf.Ticker("VTI")     # Total Market ETF

# 암호화폐
yf.Ticker("BTC-USD")  # Bitcoin
yf.Ticker("ETH-USD")  # Ethereum

# 한국 주식
yf.Ticker("005930.KS")  # 삼성전자 (코스피)
yf.Ticker("035720.KS")  # 카카오 (코스피)
yf.Ticker("035420.KS")  # NAVER (코스피)

# 환율
yf.Ticker("USDKRW=X")  # 달러/원
yf.Ticker("EURUSD=X")  # 유로/달러
```

### 여러 종목 한 번에

```python
import yfinance as yf

tickers = yf.Tickers("AAPL MSFT GOOGL")
for name, t in tickers.tickers.items():
    print(f"{name}: {t.info.get('currentPrice')}")
```

### Jina Reader 대안 (yfinance 없을 때)

```bash
# Yahoo Finance 페이지 직접 읽기
curl -s "https://r.jina.ai/https://finance.yahoo.com/quote/AAPL"

# Yahoo Finance 뉴스
curl -s "https://r.jina.ai/https://finance.yahoo.com/news/"
```

## Hacker News

테크 커뮤니티 뉴스/토론. 공개 API, 인증 불필요.

```bash
# Top Stories ID 목록
curl -s "https://hacker-news.firebaseio.com/v0/topstories.json?limitToFirst=10&orderBy=%22%24key%22"

# New Stories
curl -s "https://hacker-news.firebaseio.com/v0/newstories.json?limitToFirst=10&orderBy=%22%24key%22"

# Best Stories
curl -s "https://hacker-news.firebaseio.com/v0/beststories.json?limitToFirst=10&orderBy=%22%24key%22"

# Ask HN
curl -s "https://hacker-news.firebaseio.com/v0/askstories.json?limitToFirst=10&orderBy=%22%24key%22"

# Show HN
curl -s "https://hacker-news.firebaseio.com/v0/showstories.json?limitToFirst=10&orderBy=%22%24key%22"

# 특정 아이템 (스토리 or 댓글)
curl -s "https://hacker-news.firebaseio.com/v0/item/ITEM_ID.json"

# 사용자 정보
curl -s "https://hacker-news.firebaseio.com/v0/user/USERNAME.json"
```

### Python으로 Top 10 스토리 가져오기

```python
import json
import urllib.request

BASE = "https://hacker-news.firebaseio.com/v0"

# Top story IDs
ids = json.loads(urllib.request.urlopen(f"{BASE}/topstories.json").read())[:10]

for item_id in ids:
    item = json.loads(urllib.request.urlopen(f"{BASE}/item/{item_id}.json").read())
    print(f"[{item.get('score')}] {item.get('title')} — {item.get('url', 'HN thread')}")
```

### Jina Reader로 HN 페이지 읽기

```bash
# HN 메인
curl -s "https://r.jina.ai/https://news.ycombinator.com/"

# 특정 스레드
curl -s "https://r.jina.ai/https://news.ycombinator.com/item?id=ITEM_ID"
```

## Google Finance (Jina Reader)

```bash
# 종목 정보
curl -s "https://r.jina.ai/https://www.google.com/finance/quote/AAPL:NASDAQ"

# 시장 개요
curl -s "https://r.jina.ai/https://www.google.com/finance/"
```

## 선택 가이드

| 용도 | 추천 도구 |
|-----|---------|
| 미국 주가/재무 | yfinance |
| 한국 주가 | yfinance (종목코드.KS/.KQ) |
| 실시간 뉴스 | Yahoo Finance Jina |
| 테크 커뮤니티 | Hacker News API |
| 암호화폐 | yfinance (BTC-USD 등) |
| 환율 | yfinance (USDKRW=X 등) |
