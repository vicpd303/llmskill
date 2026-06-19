---
name: youtube
description: 유튜브 채널 정보를 입력받아 SNS 전략 프롬프트 7종을 커스터마이징하고 바로 실행하는 스킬. "내 채널 전략 짜줘", "유튜브 채널 분석해줘", "콘텐츠 캘린더 만들어줘", "SNS 전략 프롬프트 만들어줘", "채널에 맞는 프롬프트 뽑아줘" 같은 요청이 오면 반드시 이 스킬을 사용한다. 채널 URL, 채널 설명 텍스트, 콘텐츠 주제/기록 중 어떤 형태로 입력이 와도 처리한다.
---

# 유튜브 채널 SNS 전략 프롬프트 스킬

## 개요

채널 정보를 받아 → 채널 컨텍스트를 추출하고 → 7종 표준 프롬프트를 커스터마이징한 뒤 → 선택한 항목을 바로 실행해 결과물을 출력한다.

---

## Step 1: 채널 정보 수집

입력 형태는 세 가지를 모두 허용한다.

**A. 채널 URL**
URL이 주어지면 `web_fetch`로 채널 페이지를 긁어 채널명, 소개글, 대표 콘텐츠 주제를 추출한다.

**B. 채널 설명 텍스트**
사용자가 직접 설명한 경우 그대로 사용한다.

**C. 콘텐츠 기록/주제 나열**
영상 제목 목록, 주제 키워드, 업로드 기록 등이 주어진 경우 패턴을 분석해 채널 성격을 추론한다.

### 정보가 부족할 때

아래 항목이 불명확하면 실행 전에 질문한다. 추론이나 일반화로 채우지 않는다.

필수 확인 항목:
- 채널의 주요 주제/니치
- 타겟 오디언스 (누구를 위한 채널인가)
- 채널 운영 목표 (구독자 성장, 수익화, 브랜딩, 리드 확보 등)
- 콘텐츠 톤 (교육적/엔터테인먼트/커뮤니티 등)

---

## Step 2: 채널 컨텍스트 추출

수집한 정보를 아래 구조로 정리한다. 이게 이후 모든 프롬프트의 기반이 된다.

```
채널명: [채널명]
채널 URL/이메일: [있으면 기재]
니치: [구체적인 주제 영역]
타겟 오디언스: [누구인가, 어떤 수준인가]
콘텐츠 기둥: [메인 3개 이하]
서브 콘텐츠: [보조 주제들]
채널 톤: [직설적/친근함/전문적 등]
운영 목표: [구독자 성장 / 수익화 / 컨설팅 리드 / 브랜딩 등]
```

추출 후 사용자에게 보여주고 확인받는다. 틀린 부분이 있으면 수정 후 진행한다.

---

## Step 3: 7종 프롬프트 커스터마이징

확인된 채널 컨텍스트를 아래 7개 프롬프트 템플릿에 주입한다.

4번(Hook), 5번(Shorts Script)은 구체적인 영상 주제가 필요하다. 채널 컨텍스트에서 대표 주제를 하나 추론해 기본값으로 넣되, 사용자에게 변경 여부를 묻는다.

### 템플릿 세트

#### 1. Strategy Architect
```
Act as a top-tier community manager specializing in YouTube [NICHE] channels.
Analyze my channel and build a clear growth strategy. Respond in Korean.

Channel: [채널명] ([URL 또는 설명])
Niche: [니치]
Target Audience: [타겟 오디언스]
Content Pillars: [콘텐츠 기둥]
Sub Topics: [서브 콘텐츠]
Goals: [운영 목표]

Build a positioning statement, content themes, and growth opportunities.
```

#### 2. Content Pillar Creator
```
Create detailed content ideas for my YouTube [NICHE] channel. Respond in Korean.

My content pillars:
[각 기둥을 번호 목록으로]

Sub pillars: [서브 콘텐츠]

For each pillar, suggest 5+ video ideas that fit my niche.
Target audience: [타겟 오디언스]
Tone: [채널 톤]
```

#### 3. 30-Day Content Calendar
```
Create a 30-day YouTube content calendar for my channel. Respond in Korean.

Channel focus: [니치 + 채널 성격]
Content pillars: [콘텐츠 기둥]
Sub topics: [서브 콘텐츠]
Format options: 일반 영상(롱폼), 쇼츠, 커뮤니티 포스트

For each entry:
- Video/post topic
- Recommended format
- Primary objective: 노출(visibility) / 참여(engagement) / 전환(conversion)
```

#### 4. Hook-First Script
```
Create a highly engaging YouTube title + opening hook for this topic: [영상 주제]

Channel: [채널명]
Style: [채널 톤]
Audience: [타겟 오디언스]
Hook direction: [채널 성격에 맞는 훅 방향 — 통념 깨기/공감/호기심 자극 등]

Deliver clear value. End with a CTA that invites comments.
Respond in Korean.
```

#### 5. Shorts Script
```
Write a script for a YouTube Shorts video on this topic: [영상 주제]

Channel style: [채널 톤 + 성격]
Audience: [타겟 오디언스]
Structure:
  1. Hook (0–3초): [채널 성격에 맞는 오프닝 방향]
  2. Core value (4–45초): 핵심 내용 빠르게 전달
  3. CTA (마지막 5초): 댓글 유도 or 다음 영상 연결

Keep it under 60 seconds. No fluff. Respond in Korean.
```

#### 6. Engagement & Community Strategy
```
Create an engagement strategy for my YouTube channel. Respond in Korean.

Channel: [채널명]
Content type: [니치 + 채널 성격]
Tone: [채널 톤]
Audience: [타겟 오디언스]
Goal: [운영 목표]

Suggest:
- Comment prompt ideas (영상 말미에 넣을 질문 유형)
- Community post formats (커뮤니티탭 활용 방식)
- Storytelling techniques that build credibility
- Tactics aligned with the channel's primary goal: [운영 목표]
```

#### 7. Performance Optimization
```
Review my YouTube channel strategy and suggest improvements. Respond in Korean.

Channel: [채널명]
Current strategy:
- Main pillars: [콘텐츠 기둥]
- Sub content: [서브 콘텐츠]
- Target: [타겟 오디언스]
- Primary goal: [운영 목표]

Analyze:
1. Which content type likely performs best for this niche and why
2. What's missing or underutilized in this strategy
3. Specific changes to improve reach, engagement, and goal conversion
```

---

## Step 4: 실행 항목 선택

커스터마이징된 프롬프트를 사용자에게 보여준 뒤, 반드시 아래 두 가지를 물어본다. 임의로 실행하지 않는다.

**물어볼 것 1 — 어떤 항목을 실행할지**
```
1. Strategy Architect
2. Content Pillar Creator
3. 30-Day Content Calendar
4. Hook-First Script
5. Shorts Script
6. Engagement & Community Strategy
7. Performance Optimization
```
전체 실행 / 특정 번호 선택 / 나중에 따로 실행 중 선택하게 한다.

**물어볼 것 2 — 4번, 5번 선택 시**
구체적인 영상 주제가 필요하다. 채널 컨텍스트에서 대표 주제 하나를 제안하고, 사용할지 / 다른 주제를 쓸지 묻는다.

**실행 방식**
- 단일 항목: 해당 프롬프트를 즉시 실행
- 복수 항목: 순서대로 직접 응답 (번호 구분해서 출력)
- 전체 실행: 1→2→3→6→7 순서로 실행. 4, 5번은 주제 확인 후 추가

---

## 출력 원칙

- 결과물은 항상 한국어로 출력
- 채널 컨텍스트 추출 후 반드시 사용자 확인을 거친다
- 추론으로 채운 정보는 [Inference] 표시
- 확인할 수 없는 정보는 빈칸으로 두고 사용자에게 질문
- 결과물은 바로 사용 가능한 형태로 제공
