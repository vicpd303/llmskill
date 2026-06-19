# 소셜 미디어 & 커뮤니티

Twitter/X, Reddit.

## Twitter/X (twitter-cli)

### 안정적인 명령어

```bash
# 홈 타임라인 (가장 안정적)
twitter feed -n 20

# 단일 트윗 읽기 (댓글 포함)
twitter tweet URL_OR_ID

# Long-form / X Article 읽기
twitter article URL_OR_ID

# 유저 타임라인
twitter user-posts @username -n 20

# 유저 프로필
twitter user @username
```

### 불안정할 수 있는 명령어

```bash
# 트윗 검색 (Twitter가 GraphQL 엔드포인트를 자주 변경하므로 404 가능)
twitter search "query" -n 10
# 404 발생 시 업그레이드: pipx upgrade twitter-cli

# likes (2024년 이후 자기 것만 가능, 플랫폼 제한)
twitter likes
```

### 주요 참고사항

> **설치**: `pipx install twitter-cli` (v0.8.5+ 확인)
>
> **인증**: Cookie-Editor로 내보낸 후 환경변수 설정 권장.
> `export TWITTER_AUTH_TOKEN="xxx"` + `export TWITTER_CT0="yyy"`
>
> **IP 제한**: VPS/데이터센터 IP에서 followers/following 호출 시 계정 제한 위험. 로컬 환경 또는 주거용 프록시 사용 권장.
>
> **search 오류**: Twitter가 GraphQL API를 자주 수정함. 404 시 먼저 `pipx upgrade twitter-cli`. 최신 버전에서도 안 되면 upstream 미반영 상태 — `twitter feed` 로 대체.
>
> **출력 포맷**: `--yaml` 또는 `--json` 사용 시 AI agent에 더 친화적.

## Reddit (rdt-cli)

```bash
# 포스트 검색
rdt search "query" --limit 10

# 포스트 전문 + 댓글 읽기
rdt read POST_ID

# 서브레딧 탐색
rdt sub python --limit 20

# 인기 포스트
rdt popular --limit 10

# /r/all
rdt all --limit 10
```

> **설치**: `pipx install rdt-cli` (v0.4.2+). 로그인 없이 검색/읽기 가능.
> 로그인 필요 기능: `rdt feed --subs-only` (구독 목록), `rdt saved` (저장).
> `--yaml` 출력 권장.

## 선택 가이드

| 플랫폼 | 도구 | 비고 |
|--------|------|------|
| Twitter/X | twitter-cli | 인증 필요 (쿠키) |
| Reddit | rdt-cli | 인증 없이 읽기/검색 가능 |
