# 검색 도구

Exa AI 검색엔진.

## Exa AI 검색 (mcporter)

고품질 AI 검색엔진. 영문 기술/코드 검색에 강함.

```bash
# 웹 검색
mcporter call 'exa.web_search_exa(query: "query", numResults: 5)'

# 코드 컨텍스트 검색
mcporter call 'exa.get_code_context_exa(query: "code question", tokensNum: 3000)'
```

### 사용 시나리오

| 시나리오 | 명령어 |
|---------|--------|
| 일반 웹 검색 | `web_search_exa(query: "...", numResults: 5)` |
| 코드/기술 검색 | `get_code_context_exa(query: "...", tokensNum: 3000)` |

> **설치**: `npm install -g mcporter` 후 `mcporter config add exa https://mcp.exa.ai/mcp`
> Exa는 무료 티어 있음. 키 필요 없이 mcporter를 통해 사용 가능.

## 검색 도구 비교

| 도구 | 특징 | 적합한 경우 |
|-----|------|-----------|
| Exa (mcporter) | AI 기반, 영문/기술 강함 | 기술 문서, 코드, 영어 검색 |
| Jina Reader | URL 직접 읽기 | 특정 페이지 내용 추출 |
| Naver 검색 | 한국어 콘텐츠 | 한국어 뉴스/블로그 검색 |
| GitHub 검색 | 코드/레포 | 오픈소스 코드 탐색 |
| HN Algolia | 테크 커뮤니티 | 개발자 토론/트렌드 |
