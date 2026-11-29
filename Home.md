# MortalCard 專案總覽

MortalCard 是使用 Unity 開發的回合制卡牌遊戲。戰鬥規則由 GameModel 管理，GameplayPresenter 協調玩家操作與戰鬥事件，GameView 負責畫面呈現與互動。

## 戰鬥流程

玩家操作由 GameView 回傳給 Presenter。Presenter 補足選取資訊並轉成 GameAction，再交給 GameModel 執行。效果佇列更新戰鬥實體並產生事件，Presenter 將事件交給 View 更新畫面。

## 專案入口

- [系統架構與程式入口](https://github.com/SleepyMiniPond/MortalCard/blob/main/Document/SystemArchitecture.md)
- [工作追蹤](https://github.com/SleepyMiniPond/MortalCard/issues)