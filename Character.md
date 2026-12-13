# Character 角色系統

> 核對日期：2026-12-13

角色承載生命、護盾與 CharacterBuff。玩家可持有多個角色，但目前玩家死亡只由主角色決定；助戰角色死亡不單獨造成敗北。判定入口見 [PlayerEntity](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Player/PlayerEntity.cs) 與 [GameplayManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/GameplayManager.cs)。

## 生命與護盾

[HealthManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Character/HealthManager.cs) 維護生命及護盾，回傳實際變化量供事件呈現。

| 操作 | 規則 |
|---|---|
| Normal／Additional 傷害 | 護盾先吸收，剩餘傷害扣生命 |
| Penetrate／Effective 傷害 | 略過護盾，直接扣生命 |
| 治療 | 不超過最大生命 |
| 獲得護盾 | 目前上限也是最大生命 |

[CharacterEntity](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Character/CharacterEntity.cs) 組合 HealthManager 與 BuffManager。傷害公式在 Resolver 求值，Handler 套用結果；不能假設傷害 Handler 自動派送死亡時機。

## CharacterBuff

角色 Buff 具有層數、壽命、Session 與一般 GameTiming 反應，核心效果共用 [Effect 管線](https://github.com/SleepyMiniPond/MortalCard/wiki/Effect)。資料與狀態管理見 [CharacterBuffData](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/CharacterBuff/CharacterBuffData.cs) 與 [CharacterBuffManager](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Character/CharacterBuff/CharacterBuffManager.cs)。

CharacterBuff.MaxHealth 以 IIntegerValue 配置修正，只影響附著角色。PlayerBuff.MaxHealth 則影響持有方所有角色。能量由 Player 管理；CharacterBuff 不提供 MaxEnergy 屬性，其無效資料、實體、Factory 註冊與列舉成員均已移除。

## Buff 資源上限

HealthManager 與 EnergyManager 保存建構時的基礎上限，另維護目前有效上限。[GameFormula](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/GameFormula.cs) 從基礎值重新加總 Manager 有效集合中的 Buff 修正，沿用飽和整數運算，最終上限最低為 0。角色最大生命包含所屬 PlayerBuff 與自身 CharacterBuff；最大能量只包含 PlayerBuff。層數由 Value 明確引用 Level，不隱式再乘算；0 層仍是存在的 Buff，固定值不會只因層數為 0 而消失。

| 上限變化 | 目前狀態 |
|---|---|
| 上限增加 | 不補生命、護盾或能量 |
| 上限降低 | 只截斷超出新上限的目前值；護盾亦受最大生命限制 |
| 最大生命降至 0 | 生命與護盾降至 0，依既有死亡及勝負檢查處理 |
| 死亡後恢復上限 | 不因上限恢復而自動復活 |

PlayerEntity.Update 在 Action 觀察更新時，先完成本方 Buff 的 Session、壽命更新與到期清理，再求出本方所有資源上限，求值完成後才套用至 Manager，最後更新卡牌顯示資料。動態 Value 使用此更新點可見的狀態，各求值一次；不遞迴求固定點，也不保證雙方共同的原子快照。若整項公式為 None，保留該資源前次有效上限，其他可求值的資源仍正常更新。

GeneralUpdateEvent 的所有建構子都必須明確傳入 Option<PlayerResourceInfo>，沒有預設參數。上限改變時傳入 Some 快照，包含 PlayerResourceInfo 與 CharacterHealthInfo，讓畫面依事件順序更新；沒有資源更新時，呼叫端明確傳入 Option.None<PlayerResourceInfo>()。截斷不是傷害、治療或能量得失，不建立那些效果的 Result、Action 或數字動畫；生命與能量條支援上限 0。直接呼叫 BuffManager 後仍須經 Model 的 Action 更新點才會同步上限。

PlayerBuff／CharacterBuff 到期後由 Manager 在上限計算前移出集合，公式不再各自檢查 IsExpired。到期最後一次反應、已排隊效果、同 ID 重新加入與移除事件的規則集中於 [Buff 到期與反應生命週期](https://github.com/SleepyMiniPond/MortalCard/wiki/Player#buff-到期與反應生命週期)。戰後永久數值見 [Instance](https://github.com/SleepyMiniPond/MortalCard/wiki/Instance#戰後套用與提交入口)。

角色畫面見 [CharacterView](https://github.com/SleepyMiniPond/MortalCard/wiki/CharacterView)；動態增減角色仍屬 T-013。
