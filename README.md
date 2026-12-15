# 🌱 Farm Game

> 조이스틱으로 캐릭터를 움직여 땅을 일구고, 씨앗을 심어 작물을 키우는 모바일 농장 게임

| 항목 | 내용 |
|---|---|
| 개발 기간 | 2023.01.27 ~ 2023.03.29 (약 2개월) |
| 개발 환경 | Unity · C# · 모바일 |
| 개발 인원 | 1명 |

## 🎬 플레이 영상

https://youtu.be/j4-Ai-OyCww

## 🧩 핵심 코드

| 기능 | 스크립트 |
|---|---|
| 작물 심기 · 단계별 성장 | [Growing.cs](Assets/Scripts/Object_Farm/Growing.cs), [Ground.cs](Assets/Scripts/Object_Farm/Ground.cs) |
| 상점 (아이템 목록, 구매) | [Store.cs](Assets/Scripts/Game_manager/Store.cs) |
| 인벤토리 · 슬롯 | [Inventory.cs](Assets/Scripts/Player/Inventory.cs), [Slot.cs](Assets/Scripts/Player/Slot.cs), [Inven_manager.cs](Assets/Scripts/Game_manager/Inven_manager.cs) |
| 조이스틱 이동 | [PlayerController.cs](Assets/Scripts/Player/PlayerController.cs) |
| 낮 · 밤 순환 | [DayAndNight.cs](Assets/Scripts/Game_manager/DayAndNight.cs) |

## 🛠 문제 해결

**작물 성장**
- **문제**: Destroy 후 Instantiate로 다음 단계 작물을 만들려 했으나, 오브젝트가 먼저 파괴되어 새 작물이 생성되지 않음
- **해결**: 성장 단계별 모델을 자식 오브젝트로 미리 넣어 두고 `SetActive`로 전환

**상점**
- **문제**: 상점의 빈 슬롯도 버튼이 활성화되어 있어, 빈 칸을 눌러도 구매가 처리됨
- **해결**: 슬롯에 아이템이 있는지에 따라 `Button.interactable`을 바꿔 빈 슬롯은 누를 수 없게 함
