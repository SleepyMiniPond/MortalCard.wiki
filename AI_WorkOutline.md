# AI 工作指南

## 開始工作

先閱讀本文件、[編程規範](https://github.com/SleepyMiniPond/MortalCard/wiki/Coding_Standards)與[系統架構](https://github.com/SleepyMiniPond/MortalCard/wiki/SystemArchitecture)，查看[開放的 Issue](https://github.com/SleepyMiniPond/MortalCard/issues?q=is%3Aissue+is%3Aopen)並確認 Git 狀態。以程式碼為現況依據，從相關 Issue 接續進度。

系統導引見 [文件索引](https://github.com/SleepyMiniPond/MortalCard/wiki/AI_Notes_Index)。依任務影響追查 Model、資料配置、Presenter 與 View 的實際消費端；宣告型別存在不代表流程已接線。

## 執行與交付

- 文件、註解及說明使用台灣繁體中文；正式文件聚焦責任、邏輯、限制與程式入口，見 [文件原則](https://github.com/SleepyMiniPond/MortalCard/wiki/Documentation_Guidelines)。
- 臨時設計與分析放在 `.agents/working/`，不納入 Git。長期偏好記錄於 `.agents/memory.md`，正式系統文件維護於 Wiki。
- 除非明確要求，不 stage、commit 或 unstage 使用者的變更。
- 修改 Assets/Scripts 下 C# 後依專案指令執行 Unity 刷新／重新編譯，修正至 0 error，並回報 warning。
- 任務最後驗收時，依功能評估是否適合由 AI 批次製作單一功能測試卡或其他最小測試資產，交給使用者直接 Play 確認；製作與清理遵循 [臨時功能驗收資產](https://github.com/SleepyMiniPond/MortalCard/wiki/GameData_Asset_Guidelines#臨時功能驗收資產)。
- 交付說明變更、驗證範圍、未解限制及 Git 狀態。既有測試紀錄不冒充本輪驗證。

## Issue 與逐步續接

- Issue 主文維護目標、範圍、完成條件、狀態、目前步驟、下一步、最新驗證與待確認事項。討論及歷史決策留在留言，並在主文保留必要摘要。
- 零散草稿可以留在本機。每次推進、驗證或收到確認後，更新對應 Issue，再回報進度。
- 使用者要求逐步執行時，只做目前步驟。完成實作與驗證後先標示「待使用者確認」，使用者確認後才標為「已完成」、推進下一步，或於驗收完成後關閉 Issue。
- 新增的獨立工作另開 Issue，互相連結並說明順序與範圍。跨對話由 Issue 的狀態、最新驗證及待確認事項續接。

## 文件組織

沿用既有領域文件，單一規則集中維護，其他文件引用即可。新增文件依概念命名，不為每支腳本另建說明；暫態統計與詳細 API 清單交由程式查詢。

> 更新日期：2026-09-19
