# 영상 / 팟캐스트

YouTube — yt-dlp.

## YouTube (yt-dlp)

### 영상 메타데이터 가져오기

```bash
yt-dlp --dump-json "URL"
```

### 자막 다운로드

```bash
# 자막 다운로드 (영상 다운로드 없이)
yt-dlp --write-sub --write-auto-sub --sub-lang "ko,en" --skip-download -o "/tmp/%(id)s" "URL"

# 다운로드 후 .vtt 파일 읽기
cat /tmp/VIDEO_ID.*.vtt
```

### 댓글 가져오기

```bash
# 댓글 추출 (best-effort, 완전하지 않을 수 있음)
yt-dlp --write-comments --skip-download --write-info-json \
  --extractor-args "youtube:max_comments=20" \
  -o "/tmp/%(id)s" "URL"
# 댓글은 .info.json의 comments 필드에 있음
```

### 영상 검색

```bash
yt-dlp --dump-json "ytsearch5:query"
```

> **자막 주의**: 수동 업로드 자막은 안정적; 자동 생성 자막은 줄 간 중복이 있을 수 있어 후처리 필요.
> **댓글 주의**: `--write-comments`는 웹 스크래핑 기반 (YouTube Data API 아님), 일부 댓글 누락 가능.

## 선택 가이드

| 용도 | 추천 도구 |
|-----|---------|
| YouTube 자막 | yt-dlp |
| YouTube 메타데이터 | yt-dlp --dump-json |
| YouTube 검색 | yt-dlp ytsearch |
