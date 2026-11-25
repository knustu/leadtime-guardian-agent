# LeadTime Guardian 문서

처음 로컬에서 실행하려면 [프로젝트 README](../README.md)의 데모 명령을 이용합니다. 아래 표에서 구성, 구현, 검증에 필요한 문서를 찾을 수 있습니다.

| 확인할 내용 | 문서 |
| --- | --- |
| 문제 범위와 전체 구조 | [프로젝트 제안서](PROJECT_PROPOSAL.md) · [아키텍처](ARCHITECTURE.md) · [요구사항](REQUIREMENTS.md) |
| 입력과 출력 계약 | [데이터 명세](DATA_SPECIFICATION.md) · [데이터 가이드](DATA_GUIDE.md) |
| Studio와 Python 연결 | [Agent 작업 흐름](AGENT_WORKFLOW.md) · [Studio 통합](STUDIO_INTEGRATION.md) · [Agents API 실행](AGENTS_API_RUNNER.md) |
| Python Safety V6 | [구현·회귀 테스트 인계](PYTHON_SAFETY_V6_HANDOFF.md) · [C001 연결 검증](C001_INTEGRATION.md) |
| 팀원 2 검증 기록 | [2026-11-05 검증 인계](member2_v6/TEAM2_VALIDATION_SUMMARY_20261105.md) · [케이스별 검증 표](member2_v6/VALIDATION_MATRIX.md) |
| 작업 재개 | [개발 인계](WORK_HANDOFF.md) · [구현 현황](IMPLEMENTATION_STATUS.md) |

검증 결과에는 입력이 실제 Studio 출력인지 합성 fixture인지, 실행이 저장 출력의 재분석인지 신규 추론인지가 기록되어 있습니다. 사례별 결과를 인용할 때는 해당 문서의 조건을 함께 확인하세요.
