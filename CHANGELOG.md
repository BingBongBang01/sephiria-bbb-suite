# 변경 기록 (`sephiria-bbb-suite`)

## v0.0.1-plan (저장소 초기화 & 통합 계획 수립, 2026-12-26)

- 새 저장소 [`BingBongBang01/sephiria-bbb-suite`](https://github.com/BingBongBang01/sephiria-bbb-suite)를 클론하고 프로젝트 폴더 구조(`docs/`, `src/`, `tests/`, `scripts/`, `assets/`)를 구성했다.
- `README.md`, `LICENSE`(MIT), `.gitignore`, [`docs/PLAN.md`](docs/PLAN.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)를 작성했다.
- 주요 설계 확정 사항:
  - 선행 모드 `Sephiria QoL`(Workshop `3831828006`), 멀티 설치 `everyone`, ModGuard 준수 저장 구조(`SaveManager` + `Player.log` 선택형 JSONL 추출).
  - 단축키 입력 상태 머신: `F1` 짧게(자동배치), `F1+F2` 여유 있는 동시 입력 창(강제 재배치), `F1` 긴 홀드(통합 설정창, 기존 `F6` 대체), `F2` 홀드(키맵 관리창).
  - 제거 확정: 장거리 깃, 탐험 도구, 프리셋/선호/소원분수, 저체력 테두리, 지도 공개(`/revealmap`), 무기/기적/★ 배지, 의사결정 조언 및 조언 HUD, 강체 그룹화, 솔로 3슬롯 저장.
- 아직 C# 소스 이식 및 빌드는 시작하지 않았으며, 다음 단계(P1)에서 `Sephiria QoL`의 정확한 `modId` 확인 및 `BBBSuite.csproj` 골격을 생성할 예정이다.
