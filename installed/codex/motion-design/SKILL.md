---
name: motion-design
description: UI 애니메이션의 목적·움직임·타이밍을 설계하거나 개선할 때 사용한다.
license: MIT
metadata:
  author: LottieFiles
  version: 1.0.0
---

# Motion Design
움직임이 상태 변화·인과·위계·피드백을 어떻게 설명하는지 정한다. 기존 브랜드·사용자 지시와 상호작용을 우선한다.
필요한 속성만 애니메이션하고 프레임·입력 반응·레이아웃 비용을 고려한다. 레이어 수·화면 이동량·속성을 고정하지 않는다. opacity만으로 목적이 충족되면 허용한다.
reduced motion 환경과 반복 움직임의 방해를 확인하고 의미 전달이 유지되는 대안을 둔다. 타이밍 값은 경험적 출발점이며 기기·거리·동작 의미에 따라 조정한다.

필요한 참조만 읽는다:
- 속성·시간·이징: [reference/property-selection.md](reference/property-selection.md), [reference/timing-easing-tables.md](reference/timing-easing-tables.md)
- 진입·퇴장: [patterns/entrance-exit.md](patterns/entrance-exit.md)
- 상태 피드백: [patterns/state-feedback.md](patterns/state-feedback.md)
- 여러 요소의 순서: [director/choreography.md](director/choreography.md)
- 지속 효과가 요청된 경우: [patterns/ambient-continuous.md](patterns/ambient-continuous.md)

작은 수정에는 관련 동작만 검증한다. 실제 문제가 없으면 추가 레이어나 장식을 만들지 않는다.
