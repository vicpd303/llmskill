---
name: mcp-builder
description: MCP 서버·도구를 구현하거나 수정하는 요청에 사용한다.
license: Complete terms in LICENSE.txt
---

# MCP Builder
요청한 서버 기능과 실제 클라이언트·언어·기존 구조를 확인한다. 새 서버에는 필요한 도구만 설계하고 작은 수정에 전체 API 구현을 요구하지 않는다.
현재 공식 MCP·SDK 문서를 확인하고 그 스키마·전송 방식·인증 계약을 따른다. 도구 설명은 실제 수행 범위와 입력·출력을 명확히 한다. 오류·페이지 처리·속도 제한·리소스 수명은 구현한 기능에 맞게 처리한다.

- 설계 원칙: [reference/mcp_best_practices.md](reference/mcp_best_practices.md)
- TypeScript 구현: [reference/node_mcp_server.md](reference/node_mcp_server.md)
- Python 구현: [reference/python_mcp_server.md](reference/python_mcp_server.md)
- 실제 작업 평가가 필요할 때: [reference/evaluation.md](reference/evaluation.md)

해당 언어·작업 참조만 읽는다. 참조의 포괄적인 예제 개수나 전체 구현 순서를 작은 수정에 강제하지 않는다. 변경한 경로의 정상 입력·실패·권한·부작용과 실제 프로토콜 연결을 위험에 맞춰 검증한다. 별도 평가 10개를 무조건 만들지 않으며, 변경 도구는 허용된 격리 환경에서 검사한다.
