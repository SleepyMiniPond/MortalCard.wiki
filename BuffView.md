# Buff 圖示呈現

> 核對日期：2026-12-13

目前 BuffView 子系統提供玩家 Buff 圖示。卡牌 Buff 透過卡片詳情提示呈現，CharacterBuff 有資料快照不代表已有同等圖示容器。

[PlayerBuffView](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameView/BuffView/PlayerBuffView.cs) 依 Identity 訂閱 ViewModel，顯示層數及本地化提示，回收時清理訂閱。[PlayerBuffCollectionView](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameView/BuffView/PlayerBuffCollectionView.cs) 管理圖示集合，由 Factory 建立與回收。

新增／移除事件改變圖示集合；層數或 Session 等資料更新由 ViewModel 訂閱反映。GameplayView 消費 RemovePlayerBuffEvent 時先回收圖示，再從 ViewModel 移除該 Identity 並釋放響應式資料與訂閱；手動移除和到期共用此入口。RemoveCharacterBuffEvent 清除角色 Buff 的 ViewModel 資料，目前沒有角色 Buff 圖示容器。提示顯示不執行 Buff 邏輯。到期與最後一次反應規則見 [Buff 到期與反應生命週期](https://github.com/SleepyMiniPond/MortalCard/wiki/Player#buff-到期與反應生命週期)。

相關：[GameView](https://github.com/SleepyMiniPond/MortalCard/wiki/GameView)、[CardView](https://github.com/SleepyMiniPond/MortalCard/wiki/CardView)、[Factory](https://github.com/SleepyMiniPond/MortalCard/wiki/Factory)、[Player](https://github.com/SleepyMiniPond/MortalCard/wiki/Player)。
