# AI 工作指南

## 開始工作

先閱讀本文件、[編程規範](https://github.com/SleepyMiniPond/MortalCard/wiki/Coding_Standards)與[系統架構](https://github.com/SleepyMiniPond/MortalCard/wiki/SystemArchitecture)，查看[開放的 Issue](https://github.com/SleepyMiniPond/MortalCard/issues?q=is%3Aissue+is%3Aopen)並確認 Git 狀態。以程式碼為現況依據，從相關 Issue 接續進度。

系統導引見 [文件索引](https://github.com/SleepyMiniPond/MortalCard/wiki/AI_Notes_Index)。依任務影響追查 Model、資料配置、Presenter 與 View 的實際消費端；宣告型別存在不代表流程已接線。

## 執行與交付

- 文件、註解及說明使用台灣繁體中文；正式文件聚焦責任、邏輯、限制與程式入口，見 [文件原則](https://github.com/SleepyMiniPond/MortalCard/wiki/Documentation_Guidelines)。
- 臨時設計與分析放在 `.agents/working/`，不納入 Git。長期偏好記錄於 `.agents/memory.md`，正式系統文件維護於 Wiki。
- Git 操作依 [Issue 分支、驗收與 PR](#issue-分支驗收與-pr) 執行。保留使用者的暫存及工作目錄變更。
- 修改 Assets/Scripts 下 C# 後依專案指令執行 Unity 刷新／重新編譯，修正至 0 error，並回報 warning。
- 任務最後驗收時，依功能評估是否適合由 AI 批次製作單一功能測試卡或其他最小測試資產，交給使用者直接 Play 確認；製作與清理遵循 [臨時功能驗收資產](https://github.com/SleepyMiniPond/MortalCard/wiki/GameData_Asset_Guidelines#臨時功能驗收資產)。
- 交付說明變更、驗證範圍、未解限制及 Git 狀態。既有測試紀錄不冒充本輪驗證。

## Issue 與逐步續接

- 每張待辦依下方規則設定類型、範圍與工作階段。需要逐步實作時，在主文或待辦清單補充目前步驟、下一步及待確認事項。
- 零散草稿可以留在本機。每次推進、驗證或收到確認後，更新對應 Issue，再回報進度。
- 使用者要求逐步執行時，只做目前步驟。完成實作與驗證後先標示「待使用者確認」，使用者確認後才標為「已完成」並推進下一步。任務於 PR 合併後結案。
- 新增的獨立工作另開 Issue，互相連結並說明順序與範圍。跨對話由 Issue 的狀態、最新驗證及待確認事項續接。

### Issue 類型、範圍與工作階段

- **類型**每張選一種。Bug 修正既有行為，Feature 新增能力，Task 用於重構、文件與協作流程。原生 Type 無法寫入時，用 `type: Bug`、`type: Feature` 或 `type: Task`。
- **影響範圍**使用 `area:` 標籤。依主要範圍選「戰鬥規則」、「畫面與互動」、「遊戲資料」、「場景流程」或「開發流程」。確實跨系統時可複選。
- **工作階段**使用單選 Issue Field「工作階段」。欄位無法寫入時，用一個 `status:` 標籤代替，每次推進移除舊值。建立後為「待排期」，開工後為「進行中」，交付 Unity 本機驗收後為「待使用者試玩」，發 PR 後為「待 PR 審查／合併」。試玩發現需要修正時回到「進行中」。純文件或不影響操作的修改可直接進到 PR 審查。合併後保留驗收及 PR 紀錄，移除階段標籤並關閉 Issue；原生欄位則清除工作階段。
- 目前以 `type:` 與 `status:` 標籤維護。改用原生 Type 或 Issue Field 時，先核對遷移值，再移除對應的替代標籤。類型和階段各自只維護一處。
- 主文保留問題、範圍細節、可驗證的完成條件、必要驗收紀錄與 PR 連結。討論與歷史決策留在留言。歷史彙整 Issue 維持關閉。

## Issue 分支、驗收與 PR

1. 開始實作 Issue 時，從預定合併的基準建立獨立工作分支，例如 `codex/4-disposition-event`。在 Issue 記錄目標、範圍及可驗證的完成條件。
2. 需要手動試玩的功能先交付本機可玩版本。把工作階段更新為「待使用者試玩」，並列出 Unity 入口、操作步驟與預期結果。臨時場景、測試卡、資產和其 `.meta` 集中在獨立目錄，留在本機工作目錄。
3. 使用者確認後，透過 Unity 移除臨時資產及 `.meta`，檢查正式場景、Build Settings 及其他資產的引用，並依改動重新編譯與執行相關驗證。確認臨時資產及測試用設定未進提交，才暫存、提交與推送正式變更並開 PR。純文件或不影響操作的修改可直接開 PR 審查。
4. PR 描述正式變更和驗證結果，使用 `Refs #編號` 連回 Issue。使用者審查並合併後，在 Issue 記錄驗收與合併結果，再關閉 Issue。需要長期保留的回歸測試可隨正式變更提交。

## 文件組織

沿用既有領域文件，單一規則集中維護，其他文件引用即可。新增文件依概念命名，不為每支腳本另建說明；暫態統計與詳細 API 清單交由程式查詢。

> 更新日期：2026-11-29
