---
name: cyxj-hyperframes-overlay
description: XCYJ HyperFrames 전용 overlay. 사용자가 HyperFrames, HF, HTML+GSAP, website-to-video, catalog block, npx hyperframes 또는 XCYJ 튜토리얼 영상을 사용할 때 적용한다. 공식 HyperFrames 스킬에 반드시 추가해서 사용하며, 공식 스킬을 대체하지 않는다.
---

# cyxj-hyperframes-overlay

XCYJ의 HyperFrames 전용 규칙 계층이다. 먼저 공식 HyperFrames 스킬(진입점 `hyperframes`, 이후 core / animation / creative / cli / registry / media로 분기)에 따라 올바르게 구현한 다음 XCYJ의 시각·제작 규칙을 적용한다.

## 필수 읽기 순서

1. 공식 HyperFrames 스킬(GitHub 직접 연결, 16개, `npx skills`로 관리): 진입점 `hyperframes`를 가장 먼저 읽는다(READ FIRST, 구체적인 workflow로 안내). 작업에 따라 `hyperframes-core`(HTML 구조 규약), `hyperframes-animation`(애니메이션 / GSAP / 일곱 어댑터 / 쇼트 설계도), `hyperframes-creative`(디자인 / 타이포그래피 / 리듬 / 내레이션), `hyperframes-cli`(dev loop), `hyperframes-registry`(catalog 구성요소), `hyperframes-media`(TTS / 전사 / 배경 분리)를 불러온다. 완성 영상 제작법은 필요에 따라 `website-to-video` / `motion-graphics` / `embedded-captions` / `graphic-overlays` 등을 사용한다.
2. `../../notes/MY_VISUAL_DNA.md`
3. `../../notes/MY_MOTION_NOTES.md`
4. `../../rules/hyperframes/hyperframes-rules.md`
5. `../../rules/hyperframes/effects-catalog.md`

## 에셋과 템플릿(저장소 루트 `hyperframes/` 기준 경로)

다음은 실제 경로와 원래의 경로 설명이다. 리소스 폴더에는 AI 업체·도구의 SVG 로고 33개가 있고, 구성요소 등록부의 재사용 부품 기준 원본은 Remotion 쇼트 라이브러리다. 등록부는 작성 전에 반드시 확인한다. 공식 HeyGen catalog는 별도 체계이므로 혼용하지 않는다. 현재 내장 시작 템플릿은 없으며 새 영상은 빈 프로젝트에서 시작한다.

```text
资源库/logos/                         # 33 个 AI 厂商 / 工具 SVG（产品引用用真 logo）
组件库/COMPONENTS.json  # ⭐ 组件注册表（可复用零件单源 = Remotion 镜头库，写前必查）
组件库/README.md        # 组件库人读索引 + 登记仪式
参考/catalog.json                # 官方 HeyGen catalog 零件（另一套，勿混）
# 当前无内置起步模板：起新片从空白起步（npx hyperframes init --example blank）
```

구성요소를 재사용하기 전에 `组件库/COMPONENTS.json`을 먼저 확인한다. 작성 전 [BLOCKING-REUSE]에 따라 네 곳(현재 프로젝트 / 등록부 / 과거 `视频项目/已发布/` / 공식 catalog)을 검색한다. 구성요소의 **단일 기준 원본은 `组件库/`**다. `cyxj/templates/`는 폐기 예정인 사본이므로 그곳에 추가하지 않는다. 템플릿을 사용한 뒤에는 장기간 렌더링에 필요한 소재를 해당 프로젝트 자체의 `assets/`에 복사한다.

## 핵심 규칙

- 최상위 `视频制作台/`에서 CLI를 실행하지 않는다.
- 공식 스킬을 직접 수정하지 않는다.
- composition을 작성하기 전에 재사용 가능한 요소를 검색한다.
- Remotion 코드를 HyperFrames 프로젝트에 넣지 않는다.
