# [BBB] 세피리아 스위트 — 아키텍처 초안

이 문서는 [`PLAN.md`](PLAN.md)를 구현 단계(P1~P9)에서 코드 모듈로 옮길 때 따를 경계와 계약을 정의한다.

## 1. 디렉터리 및 네임스페이스 구조

- **루트 네임스페이스**: `SephiriaBbbSuite`
- **순수 C# 규칙 vs Unity/Mirror 런타임 분리**:
  - `*Rule.cs` / `ArrangeEngine.cs`: UnityEngine·Mirror 참조 금지(`netstandard2.1` 순수 C#). `tests/ArrangeTests` 및 `tests/CompatibilityChecks`에서 게임 없이 직접 테스트한다.
  - 런타임 모듈: `WorkshopModBase` 진입점(`Entry.cs`), Harmony 패치, `ModRpc`/`SyncVar<T>`, UI 계층.

```text
src/BBBSuite/
├── BBBSuite.csproj           # netstandard2.1, LangVersion 9.0, Private=false 게임 참조
├── metadata.json             # installation="everyone", dependencies=[Sephiria QoL(3831828006)]
├── Core/                     # Entry, InputChordRouter, IntegratedSettingsOverlay, Localization
├── Arrange/                  # GoalArrangement, ArrangeEngine, InventoryTransaction*, ArtifactFocus*, ArtifactLock*, StarPriority*
├── Chat/                     # ChatHistoryManager, DevChatCheats, DevChatCheatRule (/OP ALL, ↑↓)
├── CombatRecords/            # BossCombatTracker, EndOfRunComparisonUi, LeaderboardStore(SaveManager), LobbyLeaderboardProp
├── StatBreakdown/            # StatTooltipBreakdown
├── RunManagement/            # RetryCheckpoint*, BossRetryGuardRule, MultiplayerRetryCountdown
├── Difficulty/               # HardModeEase*
├── Controls/                 # SkillWhileAttacking*, NpcChatterSkip*
├── Keymap/                   # KeyRouter, KeymapBridge, KeymapModel, KeymapOverlayUi, ModKeyScanner
├── Telemetry/                # SelectiveTelemetryLog (카테고리별 [BBB_JSONL])
└── Localization/             # ko-KR.json 등 15개 언어
```

## 2. ModGuard 준수 저장 & 로그 구조

1. **설정 (`ModOptions` / `OptionsBinding`)**:
   - 단축키, 재도전 횟수/무제한, 치트 기본값, 선택형 로그 체크박스, 뿌리거둠 완화, NPC F 차단 등 사용자 설정 저장.
2. **리더보드 (`SaveManager`)**:
   - `SaveData` (`enableCloudSave = false`)를 사용해 싱글/멀티 전용 세이브 파일(`BBBSuite_Leaderboard_Solo`, `BBBSuite_Leaderboard_MP`)로 저장.
   - 직접 `System.IO.File` / `Directory` API를 쓰지 않으므로 Steam 창작마당 ModGuard 검수를 통과한다.
   - 저장 최적화: 최근 N건(예: 싱글 100런 / 멀티 100런) 상한 관리, 콤팩트 JSON/구분자 직렬화, UI에서 개별 삭제 시 해당 레코드 제거 후 재저장.
3. **진단 로그 (`Player.log` + 추출 스크립트)**:
   - 인게임에서는 선택된 카테고리만 `[BBB_JSONL] {"ts":...,"cat":...,"data":...}` 형태로 Unity `Debug.Log` 출력.
   - 외부 스크립트(`scripts/export_logs.py` 등)가 사용자의 `Player.log`에서 `[BBB_JSONL]` 라인을 읽어 `.jsonl` / `.csv` 등 분석하기 좋은 파일로 추출한다.

## 3. 멀티플레이 동기화 설계 (`ModRpc` / `SyncVar<T>`)

- Mirror 어트리뷰트(`[SyncVar]`, `[ClientRpc]`, `[Command]`)는 외부 모드 DLL에서 Weaver를 거치지 않아 동작하지 않으므로, 세피리아 공식 `SyncVar<T>` + `ModRpc`와 `HorayModAPI.RegisterNetworkPrefab` 네트워크 브릿지 오브젝트를 사용한다.
- 동기화 채널 목록:
  1. **치트 권한 (`/OP ALL`)**: `SyncVar<bool> allPlayersCheatAllowed` + `ModRpc.SendCommand`로 클라이언트의 치트 요청을 서버에서 검증 후 실행.
  2. **보스 전투 기록 & 런 종료 비교표**: 서버(`PlayerAvatar.AddDealStat` 등)에서 보스/플레이어 통계를 집계 → 전투 종료 및 런 종료 시 `ModRpc.Send`로 전체 클라이언트에 JSON/바이너리 요약 전송 → 각 참가자가 채팅 출력 및 로컬 `SaveManager` 저장.
  3. **멀티 재도전 3초 카운트다운**: 참가자가 재도전 버튼 클릭 → `ModRpc.SendCommand` → 서버가 유효성 검증 후 `ModRpc.Send`로 전원에게 3초 카운트다운 UI 시작 명령 전송 → 3초 만료 시 서버가 체크포인트 복구 실행.
  4. **리더보드 로비 석판**: 로컬 PC의 `SaveManager` 데이터를 읽으므로 클라이언트 로컬 UI로 즉시 열림(네트워크 동기화 불필요).

## 4. 구 모드 동시 활성화 가드

- `OnModLoaded` 시점에 `sephiria-mod-making.build-priorities` 또는 `sephiria-mod-making.keymap-conflict` 어셈블리가 함께 로드되어 있으면 Harmony 패치를 걸기 전 감지해 충돌 경고를 로그 및 타이틀/채팅 안내로 띄우고 이중 패치를 막는다.
