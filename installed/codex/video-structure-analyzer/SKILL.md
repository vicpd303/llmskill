---
name: video-structure-analyzer
description: 인기 숏폼, Vlog, 샤오홍슈·도우인·빌리빌리 영상, 광고 소재 또는 경쟁사 영상을 분석할 때 사용한다. 영상 링크, 스크린샷, 화면 녹화, 자막, 축어록 또는 참고 영상을 쇼트별 분석표, 흥행 원리, 재사용 가능한 구조, 주제 일괄 생성에 쓸 변수, 대본·스토리보드·prompt, 후속 영상 생성 에이전트용 JSON brief로 분석한다. 사용자가 인기 영상 분석, 영상 분해, 쇼트별 정밀 분석, 숏폼 분석, 표절 없이 이런 영상 구조 재현, 인기 영상을 바탕으로 영상 기획안 일괄 생성 등을 요청할 때도 사용한다.
metadata:
  short-description: 인기 영상을 분석하고 제작용 brief를 생성한다
---

# Video Structure Analyzer

Use this skill as the pre-production researcher for video-generation agents. The goal is not only to explain why a video works, but to produce reusable, original, machine-readable production specs.

## Core Rule

Analyze methods, structure, rhythm, and production logic. Do not copy protected expression. Avoid reproducing exact scripts, distinctive shot sequences, watermarks, creator identity, brand identity, or proprietary assets unless the user owns them or explicitly asks for analysis-only commentary.

## Input Modes

Accept any available source:

- Video URL from Xiaohongshu, Douyin, Bilibili, YouTube, Kuaishou, TikTok, Instagram, or an ad library.
- Local video, screen recording, screenshots, contact sheet, transcript, SRT/VTT, OCR text, or existing notes.
- Multiple videos when the user wants a pattern library or batch production template.

If a platform blocks direct download, use browser inspection, screenshots, transcript/OCR, page metadata, or manually sampled keyframes. State the limitation in the output.

## Workflow

1. Capture source facts:
   Title, creator/account, platform, URL, duration, visible engagement metrics, publish date if available, product/category, and any extraction limitations.

2. Extract usable evidence:
   Prefer direct transcript/subtitles and frame sampling. If available, use `ffmpeg`/`ffprobe` for duration and keyframes. For blocked web video, sample screenshots at meaningful timestamps and record the method.

3. Build the shot-level table:
   The table is the main output. Include timecode, duration, visual, shot size, action, subtitle/dialogue summary, sound, camera angle, camera movement, transition, emotional function, narrative function, and generation prompt.

4. Segment the narrative:
   Group shots into sections such as Hook, setup, proof, reveal, contrast, routine block, escalation, payoff, summary, CTA. Name the section by its job, not by vague labels.

5. Explain the viral mechanism:
   Identify hook type, curiosity gap, emotional driver, information density, rhythm, visual density, trust signals, audience fantasy/pain, repeatable meme or comment trigger, and conversion move.

6. Convert analysis into production assets:
   Produce reusable templates, variables, batch variants, script options, shot prompts, caption rules, BGM/SFX guidance, platform adaptations, and a `video_generation_brief.json`-style object.

7. Add originality guardrails:
   List what can be reused at the pattern level and what must be changed to avoid copying.

## Required Outputs

For quick requests, answer inline with these sections:

- Source facts
- One-paragraph thesis
- Shot-level table or compressed shot table
- Viral mechanism
- Reusable production template
- Batch variants or next-video ideas
- JSON brief

For substantial requests, create files in the working project:

- `*_拆解报告.html` or `*_拆解报告.md`
- `*_拉片拆解.md`
- `*_video_generation_brief.json`
- Optional `contact_sheet.jpg` and sampled frame images

When producing HTML reports, read `references/report-style.md` and follow that style contract. Prefer a dense professional analysis surface, not a marketing landing page. The accepted default is a `Viral Video Lab` report with source facts, stats, contact sheet, shot cards, production table, AI blueprint, variable slots, prompt template, and an A/B visual style toggle.

The `AI 生产蓝图` module should use the same module/card styling as adjacent sections in both A and B themes unless the user explicitly asks for a special treatment.

For key-shot overviews, generate a compact contact sheet with tight gutters. Do not use large screenshot row gaps that make the report excessively long.

## Shot Table Schema

Use this table unless the user asks for another format:

| 순서 | 쇼트 번호 | 타임코드 | 길이(초) | 화면 | 쇼트 크기 | 내용/동작 | 대사/자막 | 소리 | 카메라 각도 | 카메라 움직임 | 전환 | 감정적 기능 | 서사적 기능 | 생성 프롬프트 |
|---|---|---|---:|---|---|---|---|---|---|---|---|---|---|---|

For fast analysis, compress to:

| 쇼트 번호 | 타임코드 | 화면/동작 | 대사/자막 요약 | 감정적 기능 | 서사적 기능 | 재사용 가능한 생성 프롬프트 |
|---|---|---|---|---|---|---|

## JSON Brief

For the complete JSON contract and detailed heuristics, read `references/output-contract.md` when generating machine-readable assets.

Minimum JSON object:

```json
{
  "source": {},
  "analysis_summary": "",
  "viral_pattern": {},
  "shots": [],
  "production_template": {},
  "batch_variants": [],
  "originality_guardrails": []
}
```

## Quality Bar

- Be concrete: prefer "0-3s close-up of messy desk, abrupt zoom, anxiety hook" over "strong opening".
- Preserve timing: timecodes and durations matter because later agents need executable pacing.
- Treat empty shots as meaningful: B-roll, pauses, object close-ups, and transition shots often carry rhythm and emotion.
- Separate human-readable insight from machine-readable production specs.
- If evidence is incomplete, mark confidence and avoid pretending exact frame timing is known.
