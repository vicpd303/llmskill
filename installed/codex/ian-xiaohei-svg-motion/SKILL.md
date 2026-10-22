---
name: ian-xiaohei-svg-motion
description: Create Ian Xiaohei-style HTML/SVG motion illustrations for Chinese articles, scripts, storyboard scenes, workflow explanations, concept metaphors, and short video visual aids. Use when the user asks for 샤오헤이 SVG, 만화 느낌의 HTML, 레이어별 SVG 동작 효과, 샤오헤이 생성 이미지를 HTML/SVG로 변환, 편집 가능한 벡터 동작 효과, 말하기 내레이션용 절차 애니메이션, 손그림 만화 동작 효과, 본문 삽화 애니메이션, or wants a Xiaohei illustration style adapted into controllable HTML/SVG/GSAP output instead of raster image generation.
---

# Ian Xiaohei SVG Motion

Ian 샤오헤이의 본문 삽화 원칙을 제어 가능한 `HTML + SVG + GSAP timeline` 동작 효과로 바꾼다. 목표는 생성 이미지의 픽셀을 복제하는 것이 아니라, 글 속에서 독자가 이해해야 하는 한 가지 과정을 레이어가 있는 만화 무대로 재구성하는 것이다. 영상 녹화, 자막 cue에 맞춘 정렬, 이후 문구와 요소 수정이 쉬워야 한다.

## Core Rule

Do not auto-vectorize a PNG and animate the resulting path soup. Use raster images only as composition references. Rebuild the scene as semantic SVG groups:

```text
idea -> shot plan -> SVG layer plan -> HTML/SVG template -> GSAP timeline -> static + motion review
```

## Workflow

1. Extract one cognitive anchor from the article, script, screenshot, or storyboard scene.
2. Choose one physical metaphor: sorting, carrying, bridging, leaking, catching, folding, weighing, opening, rerouting, or falling.
3. Make Xiaohei perform the core action. If removing Xiaohei does not change the meaning, redesign.
4. Design a 16:9 white canvas with one main scene, 35%+ whitespace, and 3-5 short handwritten annotations at most.
5. Build semantic SVG groups for every moving object.
6. Animate with GSAP timeline. Use `x`, `y`, `rotation`, `scale`, `opacity`, and SVG stroke drawing. Avoid layout animations.
7. Save both a playable HTML page and a static review screenshot.
8. If this is for a 말하기 내레이션 완성 영상 project, map timeline segments to subtitle/cue timing before final render.

## Read When Needed

- Read `references/style-rules.md` before designing a new scene or judging whether the result still feels like Ian Xiaohei.
- Read `references/svg-layering.md` before writing or editing the SVG structure.
- Read `references/motion-rules.md` before writing GSAP animation.

## Output Contract

Default output folder:

```text
output/<slug>-xiaohei-svg-motion/
```

Required files:

```text
index.html
README.md
preview.png
vendor/gsap.min.js
```

Optional files:

```text
source.png        # reference image, if provided by the user
cue-map.md        # when aligning to spoken script or subtitles
```

## Reusable Assets

AI model and interface icons live in:

```text
assets/icons/
```

Use `assets/icons/index.json` as the source of truth. Keep original SVG files in subfolders and inline their complete SVG content into scene SVGs during generation, so gradients, strokes, and brand colors are preserved.

Icon rules:

- If `index.json` already has the exact model, provider, or semantic icon, use that icon. Do not replace ChatGPT, Claude, Flash lightning, Step, DeepSeek, Qwen, bug, table, chart, database, or web icons with generic boxes, stars, sparks, or abstract marks.
- When the user provides a new SVG icon, save the raw SVG under `assets/icons/<category>/`, add an entry to `index.json`, and then reference it by id in the scene plan.
- For comparison scenes, icon choice is part of the meaning. Keep model icons visually consistent in size and placement so the viewer can identify the actors before Xiaohei starts moving objects.

## Template

Use `assets/templates/xiaohei-comic-motion/` as the starter when the request resembles a hand-drawn comic scene with moving objects, arrows, annotations, or a Xiaohei action.

Use `assets/templates/xiaohei-series-reference/` when the request asks for multiple variants, a reusable series, or a broader reference set for 말하기 내레이션 explanation scenes.

Copy the template into the project output folder, then edit:

- SVG group names.
- Handwritten labels.
- Object positions.
- Timeline labels and durations.
- README notes for the scene-specific metaphor.

## Quality Gate

Before final response:

- Open the HTML in a local server.
- Check console for errors.
- Capture a static screenshot with `?static=1`.
- Capture at least one playback mid-frame when the scene has multiple beats. If available, use `?frame=mid` for a deterministic review frame.
- Visually inspect that text, arrows, Xiaohei, props, belts, pits, cards, and final impact points do not overlap.
- Confirm the animation has visible progression: context first, action second, problem/result third, summary last.
- Confirm annotations appear only after the object/action they explain.
- Remove decorative or semi-transparent guide arrows if the object motion already shows direction.
- Confirm Xiaohei is part of the action.
- Confirm the page is not just a PNG in an `<img>` tag unless the user explicitly asked for PNG-only camera moves.
