# AGENTS.md

## Working Rule
- 이 프로젝트의 에이전트 작업은 항상 이 문서를 우선 조회한다.
- 아키텍처, 진행 현황, 구현 계획이 변경되면 반드시 아래 문서들과 함께 이 문서도 즉시 갱신한다.
- 세션이 바뀌거나 작업자가 바뀌어도 동일하게 본 문서를 기준으로 컨텍스트를 이어간다.

## Memory Bank Documents
- `memory-bank/architecture.md`: 시스템 아키텍처, 기술 스택, 데이터 흐름, 실시간 동기화 전략
- `memory-bank/progress.md`: 현재 상태, 완료/진행/대기 작업, 리스크와 결정 사항
- `memory-bank/implementation-plan.md`: 단계별 구현 계획, 체크리스트, 산출물, 검증 계획

## Update Policy
- 새로운 기능 추가/변경 시:
  1. `architecture.md`에 설계 변경 반영
  2. `implementation-plan.md`에 실행 단계와 체크리스트 반영
  3. `progress.md`에 실제 진행 내역 반영
  4. 필요 시 본 `AGENTS.md`의 운영 규칙 갱신
