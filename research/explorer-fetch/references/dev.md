# 개발 도구

GitHub CLI.

## GitHub (gh CLI)

GitHub 공식 CLI. 레포, 이슈, PR, Actions, Release, API 접근.

```bash
# 인증
gh auth login
gh auth status

# 검색
gh search repos "query" --sort stars --limit 10
gh search code "query" --language python
gh search issues "query" --limit 10

# 레포지토리
gh repo view owner/repo
gh repo clone owner/repo

# Issues
gh issue list -R owner/repo --state open
gh issue view 123 -R owner/repo
gh issue create -R owner/repo --title "Title" --body "Body"

# Pull Requests
gh pr list -R owner/repo --state open
gh pr view 123 -R owner/repo
gh pr checks 123 --repo owner/repo

# Actions / CI
gh run list --repo owner/repo --limit 10
gh run view <run-id> --repo owner/repo --log-failed
gh workflow list --repo owner/repo

# Releases
gh release list -R owner/repo

# Raw API
gh api /user
gh api repos/owner/repo

# JSON 출력 (AI 파싱에 유리)
gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'
gh pr list --repo owner/repo --json number,title,state --jq '.[]'
```

> **설치**: `brew install gh` (Mac) / `apt install gh` (Linux) / https://cli.github.com
> **인증**: `gh auth login` 후 GitHub 계정 연결. 토큰 없이 60 req/hr, 토큰 있으면 5000 req/hr.

## 선택 가이드

| 용도 | 추천 도구 |
|-----|---------|
| 레포/이슈/PR 탐색 | gh CLI |
| 코드 검색 | `gh search code` 또는 Exa |
| 레포 파일 읽기 | `gh api repos/owner/repo/contents/path` |
