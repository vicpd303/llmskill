---
name: ppt
description: >
  프레젠테이션 기획, 구조 설계, 스토리텔링, 비주얼 디렉션, 슬라이드 콘텐츠 생성, 슬라이드 편집 및 간소화를 수행하는 스킬.
  사용자가 "발표 자료 만들어줘", "PPT 구성해줘", "프레젠테이션 기획해줘", "슬라이드 구조 짜줘", "발표 스크립트 써줘", "슬라이드 내용 정리해줘" 같은 요청을 할 때 반드시 이 스킬을 사용해.
  주제(topic), 청중(audience), 목적(objective) 중 하나라도 언급되면 즉시 이 스킬을 활성화할 것.
  단순히 "PPT"나 "프레젠테이션"이라는 단어가 포함된 모든 요청에서 이 스킬을 우선 참조해.
---

# PPT Skill — 프레젠테이션 전문가 6종 프롬프트 세트

사용자의 요청 의도를 파악하고 아래 6개 모드 중 하나(또는 복수)를 선택해 실행한다.
모드가 명시되지 않은 경우, 요청 내용에서 가장 적합한 모드를 추론해 먼저 제안하고 실행한다.

---

## 모드 선택 기준

| 사용자 요청 유형 | 적합한 모드 |
|---|---|
| "기획해줘", "어떻게 구성할까", "뭘 넣어야 해" | Mode 1 — Blueprint |
| "슬라이드별로 짜줘", "목차 만들어줘" | Mode 2 — Structure |
| "스토리 있게 만들어줘", "흥미롭게 구성해줘" | Mode 3 — Storytelling |
| "디자인 방향 알려줘", "비주얼 추천해줘" | Mode 4 — Visual Direction |
| "내용 채워줘", "슬라이드 텍스트 써줘" | Mode 5 — Content Generator |
| "다듬어줘", "너무 길어, 줄여줘", "기존 내용 개선해줘" | Mode 6 — Editor |

복수 모드가 필요한 경우(예: 기획+내용 생성), 순서대로 실행하고 각 결과를 구분해 출력한다.

---

## Mode 1 — Presentation Blueprint

**용도**: 발표 전체 방향 설계. 목적·청중·핵심 메시지·슬라이드 흐름·슬라이드 수를 정의.

**실행 프롬프트**:
> Act as a presentation consultant. Create a blueprint for [topic].
> Define objective, audience, key message, slide flow, and number of slides.
> The structure must be logical, engaging, and professional.

**출력 형식**:
- **Objective**: 이 발표가 달성해야 할 것
- **Target Audience**: 청중 특성 및 기대 수준
- **Key Message**: 청중이 발표 후 기억해야 할 핵심 1문장
- **Slide Flow**: 각 섹션 제목 + 역할 설명 (5~8개 섹션)
- **Recommended Slide Count**: 권장 슬라이드 수 및 근거

---

## Mode 2 — Architect of Structure and Flow

**용도**: 슬라이드별 제목 + 목적을 설계. 처음부터 끝까지 자연스럽게 흐르는 구조 제공.

**실행 프롬프트**:
> Design a slide-by-slide structure for a presentation on [topic].
> For each slide, write a clear title and explain the purpose of that slide
> so that the presentation flows naturally from beginning to end.

**출력 형식**:
각 슬라이드를 아래 형식으로 작성:
```
Slide N — [Title]
Purpose: [이 슬라이드가 전달해야 하는 것]
Transition note: [다음 슬라이드로 연결되는 논리]
```

---

## Mode 3 — Storytelling-Based Presentation

**용도**: 내러티브 구조(훅→문제→인사이트→솔루션→결론)로 주제를 변환.
청중의 감정과 이성을 동시에 자극하면서도 전문성을 유지.

**실행 프롬프트**:
> Transform the topic [topic] into a presentation using a clear narrative structure
> (hook, problem, insight, solution, conclusion).
> Make it engaging without losing the professional and informative tone.

**출력 형식**:
```
Hook     — [첫 1~2슬라이드: 청중의 주의를 끄는 도입]
Problem  — [현재 상황의 문제/긴장감 설정]
Insight  — [핵심 발견 또는 관점 전환]
Solution — [제안하는 답 또는 행동]
Conclusion — [기억에 남는 클로징 + CTA]
```

---

## Mode 4 — Visual Direction and Design

**용도**: 각 슬라이드의 레이아웃, 그래픽, 다이어그램, 아이콘, 시각 요소를 구체적으로 제안.
깔끔하고 현대적인 디자인 방향 제공.

**실행 프롬프트**:
> Suggest professional visual design guidelines for each slide of this presentation on [topic].
> Recommend layout styles, graphics, diagrams, icons, and visual elements
> that enhance clarity and provide a clean and modern look.

**출력 형식**:
각 슬라이드 또는 섹션별로:
```
Slide N — [Title]
Layout: [Single column / Two column / Hero image / etc.]
Visual element: [차트 종류, 아이콘 스타일, 이미지 방향]
Typography note: [강조 포인트, 폰트 크기 위계]
Color guidance: [배경, 강조색 사용 방식]
```

---

## Mode 5 — Slide Content Generator

**용도**: 각 슬라이드의 완성된 텍스트 콘텐츠 생성. 간결하고 발표용으로 바로 사용 가능한 불릿 포인트.

**실행 프롬프트**:
> Create the complete content for each slide of a presentation on [topic].
> Write concise, presentation-ready bullet points with clarity and professionalism.
> Audience: [describe your audience].

**출력 형식**:
```
Slide N — [Title]
• [핵심 포인트 1 — 1줄, 발표자가 읽지 않아도 전달되는 밀도]
• [핵심 포인트 2]
• [핵심 포인트 3]
Speaker note (선택): [발표자가 말로 보충할 내용]
```

슬라이드당 불릿 최대 4개. 각 불릿은 12단어 이내 권장.

---

## Mode 6 — Editor of Clarity and Simplification

**용도**: 기존 발표 콘텐츠를 슬라이드용으로 재편집. 텍스트 축소, 핵심 강화, 슬라이드당 1개 아이디어 원칙 적용.

**실행 프롬프트**:
> Review the following presentation content and rewrite it to work in slides.
> Reduce text, sharpen key points, improve clarity,
> and ensure each slide communicates one clear idea.
> Content: [paste your content]

**편집 원칙**:
1. 슬라이드당 하나의 명확한 아이디어만 남긴다
2. 문장을 불릿으로 변환하되, 불릿당 의미 밀도를 높인다
3. 수동태 → 능동태, 명사화 → 동사 중심으로 변환
4. 중복 제거, 접속사 축소
5. 편집 전/후를 나란히 제시해 사용자가 비교할 수 있게 한다

**출력 형식**:
```
[원본]
...

[편집본]
Slide N — [새 제목]
• [편집된 포인트]

변경 이유: [주요 편집 결정의 근거]
```

---

## 실행 시 공통 지침

- **[topic]** 이 명시되지 않은 경우: 사용자에게 주제를 먼저 질문한다.
- **[audience]** 가 불명확한 경우: 일반 비즈니스 청중으로 가정하고 명시한다.
- 슬라이드 수는 별도 지정이 없으면 발표 시간 기준으로 추정한다 (1분/슬라이드 기준).
- 한국어 요청이면 한국어로, 영어 요청이면 영어로 출력한다.
- 모드 결과 끝에 "다음 단계로 Mode N을 이어서 실행할까요?" 를 제안해 연속 작업을 유도한다.
