# 기술 문서

Unity 6 (URP 2D) · C# · 새 Input System · PrimeTween

## 설계 원칙

| 원칙 | 내용 | 이유 |
|---|---|---|
| **데이터 주도** | 기물의 외형·비용·행마법은 전부 ScriptableObject. 행마법은 `MovePattern`(방향 / 연속 이동 / 사거리 / 빈 칸 이동 / 잡기 / 진영별 방향 반전)의 조합 | 새 기물(변형 체스 기물 6종 포함)을 코드 수정 없이 에셋만으로 추가 |
| **승패 판정은 한 곳에서** | `StageDirector`만 승패를 선언하고, 상점·HUD·기록은 그 결과를 구독 | 판정이 두 곳에 있으면 서로 어긋나는 버그가 생김 |
| **좌표 변환 단일화** | 격자↔월드 변환은 `BoardGrid`만 담당. 칸 찾기는 Collider 없이 계산으로 | 보드 크기를 바꿔도 다른 코드는 그대로 |
| **연출 격리** | 모든 트윈은 `Fx` 한 파일을 거치고, 연출 수치는 `TweenPresets` 에셋에 모음 | 게임 로직이 애니메이션 라이브러리에 묶이지 않음 |
| **소리 격리** | 효과음은 `Sfx.Play(SfxId.X)` 한 곳에서, 소리 파일·음량은 데이터 에셋으로 | 소리 교체·조절을 코드 없이 |
| **연출이 실패해도 게임은 보이게** | 등장 연출을 크기 0에서 시작하지 않음 | 트윈이 끊겨도 오브젝트가 사라진 채 남지 않음 |

## 주요 시스템

```mermaid
flowchart LR
    Input[BoardInput<br/>포인터→칸] --> Drag[DragController<br/>집기·놓기·캐슬링]
    Drag --> Move[MoveResolver<br/>MovePattern 해석]
    Drag --> Combat[CombatResolver<br/>위치 기반 잡기]
    Turn[TurnManager<br/>턴·AP] --> Director[StageDirector<br/>웨이브·승패 판정]
    Director --> Enemy[EnemyMover<br/>BFS 최단 경로]
    Director --> Wave[WaveSpawner<br/>착지 칸 예고]
    Enemy --> Threat[ThreatView<br/>다음 턴 미리 보기 '!']
    Wave --> Ping[DangerPingView<br/>착지 경고]
    Combat --> Feel[Fx · Sfx<br/>배너·불꽃·이펙트]
    Director --> Duel[ChessRules · ChessAI<br/>최종전 체스]
```

### 적 AI — BFS 최단 경로
- 킹 칸에서 시작해 모든 칸까지의 거리를 BFS로 한 번 계산하고, 각 적은 거리가 줄어드는 칸으로 한 칸 이동합니다.
- 다른 적이 있는 칸은 통과할 수 없는 벽으로 보고, **킹에 가까운 적부터** 움직여 대열이 정체되지 않게 했습니다.

### 위협 표시 — 다음 적 턴 시뮬레이션
- 플레이어 턴 동안 짧은 간격으로, **실제 적 턴과 똑같은 순서**(웨이브 착지 → 킹에 가까운 적부터 이동, 중갑병은 2칸)를 가벼운 복사본 위에서 미리 돌립니다.
- 그 결과 잡히거나 깔릴 기물에 '!'를 띄웁니다. 실제 보드는 건드리지 않습니다.

### 최종전 체스 AI
- 체스 규칙 엔진(`ChessRules`, 탐색용 `SearchBoard`) 위에서 알파-베타 탐색으로 후보 수를 평가합니다.
- 초심자 상대이므로 최선의 수만 두지 않고 점수에 따라 확률적으로 고르며, 가끔 그럴듯한 실수를 합니다. 난이도 값은 `AIProfile` 에셋에서 조정합니다.

### 메타 진행
- 보스 클리어 수·검은 왕관·해금한 특수 기물은 게임을 꺼도 남는 기록으로 저장되고, 해금한 기물은 다음 런부터 상점에 나옵니다.

### AI 복기 리포트
- [별도 문서](AI_REPORT.md)
