---
name: accessibility-review
description: 디자인·페이지의 접근성을 요청한 WCAG 버전·수준에 맞춰 점검할 때 사용한다.
argument-hint: <Figma URL, URL, or description>
---

# accessibility-review

목표 WCAG 버전·수준과 확인할 화면·동작을 정한다. 실제 대비·키보드 접근·포커스·레이블·오류·읽기 순서·보조기술 동작 중 관련된 것을 검사한다.
WCAG 2.1의 2.5.5 44×44 CSS px는 AAA다. WCAG 2.2의 2.5.8 AA는 24×24 CSS px와 간격 등 예외를 규정한다. 목표 수준의 필수 기준과 더 나은 사용성을 위한 권장을 구분하고 예외를 확인한다.
근거: https://www.w3.org/WAI/WCAG21/Understanding/target-size.html 및 https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
정적 이미지에서 실제 키보드·스크린리더 통과를 단정하지 않는다. 자동 검사 범위를 고정 비율로 말하지 않고 수동 확인·미확인 항목을 분리한다. 문제는 위치·재현·영향·관련 기준·수정안으로 연결하며 티켓 생성은 요청받은 경우에만 한다.
