---
name: shorts-scriptwriter
description: 영어 YouTube Shorts 대본 자동 생성 스킬. 사용자가 트렌드 토픽, 뉴스 제목, 이슈 키워드를 인풋으로 주면 즉시 완성 대본을 출력한다. "대본 써줘", "스크립트 만들어줘", "이거 쇼츠로", "script for", "write a script" 같은 요청이 오면 반드시 이 스킬을 사용해. AI/테크 및 재테크/경제 니치의 영어 Shorts 채널 운영자를 위한 스킬이며, 토픽 분석부터 완성 대본 출력까지 전 과정을 자동 처리한다.
---

# Shorts Scriptwriter — 영어 YouTube Shorts 대본 자동 생성

## 목적
트렌드 토픽 하나를 인풋으로 받아서
완성된 영어 YouTube Shorts 대본을 즉시 출력한다.

---

## 핵심 원칙

**Shorts 대본은 3가지로 끝난다.**
1. **Hook** — 첫 3초. 시청자가 스크롤을 멈추게 만드는 한 문장.
2. **Body** — 핵심 정보 전달. "왜 중요한가 + 너한테 미치는 영향"
3. **CTA** — 마지막 3초. 댓글/팔로우 유도 또는 열린 질문.

**길이 자동 판단 기준:**
- 단일 사건 + 명확한 임팩트 → 30–35초 (약 75–90단어)
- 배경 설명 필요 + 다중 포인트 → 45–50초 (약 110–130단어)
- 복잡한 경제/기술 이슈 → 55초 max (약 140단어). 절대 초과 금지.

**니치 자동 판단 기준:**
- 모델 출시 / 빅테크 발표 / AI 규제 / 테크 기업 실적 → AI/Tech 톤
- 주가 / 금리 / 해고 / IPO / 암호화폐 → Finance/Economy 톤
- 둘 다 해당 (예: AI 해고, AI IPO) → 두 니치 교차 톤 사용

---

## 대본 구조 템플릿

### Hook (3초 / 1–2문장)
**목적**: 스크롤 멈추기. 질문형, 충격 수치, 반전 중 하나.

패턴 옵션:
- `[Company/Person] just [shocking action] — and it changes everything.`
- `What if I told you [counterintuitive fact]?`
- `[Number] [people/jobs/dollars] — gone. Here's why.`
- `This happened [today/this week] and nobody's talking about it.`

### Body (20–45초 / 핵심 3포인트 이내)
**구조**: What happened → Why it matters → What it means for YOU

규칙:
- 문장당 최대 15단어
- 전문 용어 사용 시 즉시 1문장 설명
- 숫자/수치 반드시 포함 (신뢰도 + 공유 유도)
- "You" 직접 호칭 2회 이상

### CTA (3초 / 1문장)
패턴 옵션:
- `Drop a comment — would you [관련 행동]?`
- `Follow for daily [AI/money] moves you can't afford to miss.`
- `What do you think happens next? Comment below.`

---

## 출력 형식

인풋 토픽을 받으면 아래 형식으로 즉시 출력:

```
TOPIC: [토픽]
NICHE: [AI/Tech | Finance | Both]
LENGTH: [초] (~[단어수] words)
---

[HOOK]
[본문 대사]
[CTA]

---
WORD COUNT: [숫자]
ESTIMATED DURATION: [초]
NOTES: [톤/특이사항]
```

---

## 실제 예시

### 인풋
`Atlassian laid off 1,600 employees because of AI`

### 출력
```
TOPIC: Atlassian AI layoffs — 1,600 employees cut
NICHE: Both (AI + Finance)
LENGTH: 45초 (~115 words)
---

The company behind Jira and Confluence just cut 1,600 jobs.
Not because business is bad — because AI is doing their work now.

Atlassian's CEO said straight up:
AI changed what skills we need.
So they replaced people with models.

Here's what's wild —
Revenue is still growing.
They're cutting costs AND making more money at the same time.

This is the playbook now.
Big tech figures out AI can do the job cheaper,
they restructure,
stock goes up.

The workers pay the price.

So ask yourself:
Is your job on that list?

Follow for daily AI moves that actually affect your money.

---
WORD COUNT: 112
ESTIMATED DURATION: 44초
NOTES: Finance/AI 교차 톤. 감정 유발 후 개인화로 마무리.
```

---

### 인풋
`Fed holds interest rates, gold drops 6 days in a row`

### 출력
```
TOPIC: Fed rate hold + gold 6-day decline
NICHE: Finance
LENGTH: 35초 (~88 words)
---

The Fed just held rates again.
And gold is down for the 6th straight day — sitting at $4,849.

Here's what that means for you:

The Fed isn't cutting.
That means borrowing stays expensive.
That means the economy stays under pressure.

And gold — usually the safe haven —
is telling us investors are moving money somewhere else.

The question is: where?

If you're holding gold right now,
this is the moment to pay attention.

Drop a comment — are you buying the dip or getting out?

---
WORD COUNT: 87
ESTIMATED DURATION: 34초
NOTES: Finance 톤. 수치 두 개 포함. 마지막에 양자택일 질문으로 댓글 유도.
```

---

## 품질 체크리스트

대본 출력 전 내부 확인:

- [ ] Hook이 3초 안에 끝나는가?
- [ ] "You" 또는 "your"가 2회 이상 들어갔는가?
- [ ] 숫자/수치가 최소 1개 포함됐는가?
- [ ] 55초(140단어) 초과하지 않는가?
- [ ] CTA가 명확한 행동 유도인가?
- [ ] 전문 용어를 그대로 쓰지 않았는가?

---

## 주의사항

- 대본은 영어로만 출력
- 한국어 설명은 NOTES 섹션에만 허용
- 단어 수는 반드시 계산해서 표기
- [Inference] AI 보이스/아바타 낭독 기준 말하기 속도는 약 2.5단어/초 — 실제 녹음 시 차이 날 수 있음
