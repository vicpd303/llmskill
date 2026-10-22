---
name: insane-search
description: 요청한 웹 원문을 일반 검색·페이지 도구로 읽지 못할 때 대체 접근 경로를 점검하는 데 사용한다.
---

# Web Access Fallback
현재 도구로 확보한 본문이 요청에 충분한지 먼저 확인한다. HTTP 200이나 빈 HTML은 원문 확보의 증거가 아니다. 사용자가 접근 가능한 공개·인증된 자료의 범위에서 작업한다.
플랫폼의 공식 API·내보내기 경로가 실제 제공되면 먼저 사용한다. 공개 비공식 엔드포인트와 공식 API를 구분하고 현재 지원 상태를 확인한다. 유료벽·인증·접근 제한을 우회했다고 주장하지 않는다.

엔진이 필요한 경우 스킬 폴더를 작업 디렉터리로 사용해 `python3 -m engine --help`로 실제 인자를 확인한다. `engine/`가 단일 구현 경로다. 기본 시도 한도 안에서 본문 유효성을 검사하고 성공하면 종료한다. 같은 실패를 그대로 반복하거나 모든 조합을 무조건 소진하지 않는다.
현재 설치된 런타임·브라우저 도구를 확인한다. 가상의 Playwright MCP나 전역 설치를 전제하지 않고, 부족한 의존성만 격리된 환경에 설치한다. 확보하지 못하면 이유와 사용 가능한 출처를 명시한다.

필요한 참조만 읽는다. 참조의 예시 명령은 현재 CLI·도구 스키마를 확인한 뒤 사용하며, 이미 성공한 요청에 추가 우회 절차를 적용하지 않는다.
- API·피드: [references/public-api.md](references/public-api.md), [references/json-api.md](references/json-api.md), [references/rss.md](references/rss.md)
- 미디어·자막: [references/media.md](references/media.md)
- 브라우저가 필요한 페이지: [references/playwright.md](references/playwright.md)
- 엔진 실패 원인 분석: [references/fallback.md](references/fallback.md), [references/tls-impersonate.md](references/tls-impersonate.md)
- 네이버: [references/naver.md](references/naver.md)
엔진을 수정할 때는 사이트별 하드코딩을 범용 엔진에 넣지 않고 런타임 힌트와 범용 검증을 구분한다.
