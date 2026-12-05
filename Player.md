# Player 玩家系統

> 核對日期：2026-12-05

> 資源上限相關規則對應 [PR #15](https://github.com/SleepyMiniPond/MortalCard/pull/15)；合併前以該 PR 分支為準。

[PlayerEntity](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/PlayerEntity.cs) 是戰鬥控制單位，組合角色、卡牌、能量與 PlayerBuff。MainCharacter 死亡即視為玩家死亡。Ally 另有好感度與來源 Instance，Enemy 另有 AI 選牌及回合資源配置。

## 資源與 Buff

[EnergyManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/EnergyManager.cs) 維護合法能量範圍。雙方在回合開始恢復能量，主動出牌支付費用，效果可另行增減。

[DispositionManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/DispositionManager.cs) 管理友軍好感度；[DispositionLibrary](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/DispositionLibrary.cs) 將目前數值對應至回合能量恢復與抽牌數。

PlayerBuff 可藉 GameTiming 執行共用效果，也可提供公式查詢的屬性修正。可建立的屬性以 [PlayerBuffLifePropertyData](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/PlayerBuff/PlayerBuffLifePropertyData.cs) 為準；列舉成員不保證有資料實作或完整消費端。壽命與記憶見 [Session](https://github.com/SleepyMiniPond/MortalCard/wiki/Session)，效果來源規則見 [Effect](https://github.com/SleepyMiniPond/MortalCard/wiki/Effect)。

PlayerBuff.MaxEnergy 影響持有方的共享能量上限，MaxHealth 影響持有方全部角色的生命上限。PlayerEntity 的 Action 更新負責重新計算與套用，Manager 維護目前值邊界；增加上限不補目前值，降低時截斷超出部分。求值時序、缺值、過期與事件契約集中於 [Buff 資源上限](https://github.com/SleepyMiniPond/MortalCard/wiki/Character#buff-資源上限)。

## 卡片管理

[PlayerCardManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/PlayerCardManager.cs) 協調五種一般區域與 PlayingCard 暫態。

- 出牌先離開手牌，結算期間留在 PlayingCard；結束時 Dispose／AutoDispose 進入 ExclusionZone，其餘進入 Graveyard。
- Recycle 僅嘗試將剛打出且位於墓地的該卡移回手牌。
- 回合清手先固定資格與目的地，再提交移牌事件及生命週期效果。
- 全域查找含 PlayingCard；一般反應不包含 DisposeZone。

不同操作的移牌及觸發契約集中於 [Card](https://github.com/SleepyMiniPond/MortalCard/wiki/Card)，避免將效果棄牌與出牌離場規則混為一談。

## 跨戰鬥狀態

AllyInstance 保存跨戰鬥的 Domain 狀態。勝利後依原身份與順序提交持久形態、剩餘 HP 與好感度，能量回滿。磁碟存檔仍未實作，詳見 [Instance](https://github.com/SleepyMiniPond/MortalCard/wiki/Instance)。
