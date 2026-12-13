# Player 玩家系統

> 核對日期：2026-12-13

[PlayerEntity](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/PlayerEntity.cs) 是戰鬥控制單位，組合角色、卡牌、能量與 PlayerBuff。MainCharacter 死亡即視為玩家死亡。Ally 另有好感度與來源 Instance，Enemy 另有 AI 選牌及回合資源配置。

## 資源與 Buff

[EnergyManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/EnergyManager.cs) 維護合法能量範圍。雙方在回合開始恢復能量，主動出牌支付費用，效果可另行增減。

[DispositionManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/DispositionManager.cs) 管理友軍好感度；[DispositionLibrary](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/DispositionLibrary.cs) 將目前數值對應至回合能量恢復與抽牌數。

PlayerBuff 可藉 GameTiming 執行共用效果，也可提供公式查詢的屬性修正。可建立的屬性以 [PlayerBuffLifePropertyData](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/PlayerBuff/PlayerBuffLifePropertyData.cs) 為準；列舉成員不保證有資料實作或完整消費端。壽命與記憶見 [Session](https://github.com/SleepyMiniPond/MortalCard/wiki/Session)，效果來源規則見 [Effect](https://github.com/SleepyMiniPond/MortalCard/wiki/Effect)。

PlayerBuff.MaxEnergy 影響持有方的共享能量上限，MaxHealth 影響持有方全部角色的生命上限。PlayerEntity 的 Action 更新負責重新計算與套用，Manager 維護目前值邊界；增加上限不補目前值，降低時截斷超出部分。求值時序、缺值、過期與事件契約集中於 [Buff 資源上限](https://github.com/SleepyMiniPond/MortalCard/wiki/Character#buff-資源上限)。

## Buff 到期與反應生命週期

PlayerBuffManager 與 CharacterBuffManager 在每次 Model 觀察 Action 時，先更新 Session 與壽命，再移除過期實體；更新結果明確區分仍存在的 Updated 與已移除的 Removed。回合壽命於 AfterTurnEnd 減少。Level 為 0 本身不是移除條件，未過期的零層 Buff 仍保留。

PlayerEntity.Update 先完成本方玩家與所有角色的 Buff 清理，再重算資源上限及卡牌資訊，回傳完整事件清單。到期的 PlayerBuff 發出 RemovePlayerBuffEvent，CharacterBuff 發出包含角色 Identity 的 RemoveCharacterBuffEvent；移除者不再出現在 GeneralUpdateEvent 的更新清單。玩家 Buff 的新增、改層、手動移除、Session／壽命更新與到期亦會促使反應牌區的卡牌資訊重新產生，避免保留舊威力與費用。

Timing 先固定候選來源，再觀察 Action 更新壽命，最後依快照規劃效果。一回合 Buff 在最後一次 AfterTurnEnd 到期時，仍可執行這次反應；來源被移除也不取消本次已固定或已排隊的效果，執行時可沿保存的 Triggered 來源讀取層數。移除只影響後續 Timing 候選及即時集合查詢，不保證舊效果讀到的其他戰鬥狀態不變。例如最後一次傷害仍執行，但到期的容量與卡牌加成已退出集合。

到期後再套用相同資料 ID，會建立新 Identity、新壽命及 Session，而非修改已過期實體。排隊的移除命令若指定的舊實體已離開集合，安靜 No-op，不重複產生移除事件，也不移除同 ID 的替代實體；改層命令沿既有資料 ID 語意操作，執行時找不到該 ID 則 No-op。新增命令遇到已過期壽命（例如動態回合數為 0）亦 No-op，不產生互相矛盾的新增／移除事件。

畫面清理見 [Buff 圖示呈現](https://github.com/SleepyMiniPond/MortalCard/wiki/BuffView)，資源截斷見 [Buff 資源上限](https://github.com/SleepyMiniPond/MortalCard/wiki/Character#buff-資源上限)。直接呼叫 Manager 的操作仍須經 Model 更新邊界才會完整同步。

## 卡片管理

[PlayerCardManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/PlayerCardManager.cs) 協調五種一般區域與 PlayingCard 暫態。

- 出牌先離開手牌，結算期間留在 PlayingCard；結束時 Dispose／AutoDispose 進入 ExclusionZone，其餘進入 Graveyard。
- Recycle 僅嘗試將剛打出且位於墓地的該卡移回手牌。
- 回合清手先固定資格與目的地，再提交移牌事件及生命週期效果。
- 全域查找含 PlayingCard；一般反應不包含 DisposeZone。

不同操作的移牌及觸發契約集中於 [Card](https://github.com/SleepyMiniPond/MortalCard/wiki/Card)，避免將效果棄牌與出牌離場規則混為一談。

## 跨戰鬥狀態

AllyInstance 保存跨戰鬥的 Domain 狀態。勝利後依原身份與順序提交持久形態、剩餘 HP 與好感度，能量回滿。磁碟存檔仍未實作，詳見 [Instance](https://github.com/SleepyMiniPond/MortalCard/wiki/Instance)。
