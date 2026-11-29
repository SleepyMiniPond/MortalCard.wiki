# GameData 資料定義層

> 核對日期：2026-11-30

GameData 定義卡牌、Buff、玩家與反應規則的配置。ScriptableObject 是 Unity 資產容器，內部 Data 並非全都是 ScriptableObject，也不是由型別強制保證的不可變資料。

## 內容來源

| 來源 | 責任 |
|---|---|
| [GameContentCatalog](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Scriptable/GameContentCatalog.cs) | Standard／Override 卡牌與三種 Buff 的權威資產集合 |
| [AllPlayerScriptable](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Scriptable/AllPlayerScriptable.cs) | Ally／Enemy 配置 |
| [DeckScriptable](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Scriptable/DeckScriptable.cs) | 牌組配置 |
| [LocalizationData](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Scriptable/LocalizationData.cs) | 單一語系的六類本地化文字，以分類與 ID 查詢 |
| [DispositionSettings](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Scriptable/DispositionSettings.cs) | 各語系共用的好感度區間、回復氣力與抽牌規則 |
| [ScriptableDataLoader](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/Presenter/Gameplay/ScriptableDataLoader.cs) | 讀取上述來源供戰鬥建構使用 |

依 [資產製作規範](https://github.com/SleepyMiniPond/MortalCard/wiki/GameData_Asset_Guidelines) 重新產生目錄並驗證。Build／Play Mode Gate 共用 [GameDataValidator](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/Editor/GameDataValidator.cs)，防止目錄遺漏、引用錯誤與不支援的效果進入 Runtime。

巢狀內容驗證先執行共同規則，再執行各資產專屬規則；卡牌及三種 Buff 共用同一份檢查清單。[ValueConditionValidator](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/Editor/ValueConditionValidator.cs) 負責條件、整數運算與靜態溢位檢查，GameDataValidator 保留資產路徑、驗證順序及訊息去重。新增共同規則應接到共同入口，避免漏驗某種資產。

## 本地化來源與好感度設定

> T-032（[#11](https://github.com/SleepyMiniPond/MortalCard/issues/11)）已通過使用者本機驗收，程式尚待 PR 合併；本節描述待合併版本。

文字的唯一編輯來源是 `Assets/ScriptableObjects/LocalizationData.asset`，內含卡牌、CardBuff、PlayerBuff、玩家、關鍵字、UI 六類表。前五類使用 `LocalizationTitleEntry`（Id／Title／Info），UI 使用 `LocalizationInfoEntry`（Id／Info）。Id 在同一分類內保持唯一且不可隨翻譯改名；不同分類可以使用相同 Id。

`ScriptableDataLoader` 由 Main 場景的序列化引用讀取文字資產，將清單轉成既有唯讀字典契約；Context 固定本次建構的設定，BattleBuilder 建立 LocalizeLibrary，View 仍以 `Get(分類, ID)`／`TryGet` 查詢。因此目前修改文字後須重新進入戰鬥，修改 LocaleCode 也不會直接切換正在顯示的語言。

文字可透過 `MortalGame → 本地化 → 文字編輯器` 的表格分類與搜尋編輯，支援多行說明、Undo、儲存及建立缺漏項目。CardData／CardBuff／PlayerBuff Inspector 頂部提供對應 ID 的定位入口；製作流程見 [資產製作規範](https://github.com/SleepyMiniPond/MortalCard/wiki/GameData_Asset_Guidelines#本地化與好感度編輯)。

`Assets/ScriptableObjects/DispositionSettings.asset` 是獨立的遊戲規則資產，由 `MortalGame → 遊戲設定 → 好感度設定` 定位後在 Inspector 編輯。Entries 的順序決定區間：Range 依序累加，`[2, 3]` 分別涵蓋 0–1、2–4，最大好感度為總長度減 1。每列保存 Id、Range、RecoverEnergyPoint、DrawCardCount；名稱與說明則以同一 Id 查詢關鍵字文字。各語系共用數值，不複製規則設定。

GameDataValidator 驗證必要文字、重複 ID、實際配置之卡牌類型、Runtime Factory 產生的屬性關鍵字、CardBuff 觸發時機，以及好感度 ID、選卡 Prefab 配置與 Presenter 使用的必要 UI Key；不將所有未使用列舉視為缺字。描述參數依顯示端提供的 cost／power、level、PlayerBuff 整數 Session 及既有合成描述契約檢查。好感度設定另檢查空清單、空／重複 ID、非正區間、負數恢復／抽牌與區間總和溢位。

### 多語系格式預留

每份 LocalizationData 使用 LocaleCode 識別語系，目前為 `zh-TW`；未來可建立 `en`、`ja` 等獨立資產，各語系沿用相同分類與 ID。Title／Info 可翻譯與調整語序，但 `{:power}`、`{:cost}`、`{:level}`、Session／合成參數及 UI 的 `{0}`／`{1}` 名稱保持穩定。

這是資料格式預留，目前沒有語系 Catalog、缺譯回退或遊戲內即時切換。後續在載入邊界擴充語系選擇與回退，並處理 Context 快照、畫面重新渲染、字型、文化格式與翻譯交換，範圍見 [T-033／#13](https://github.com/SleepyMiniPond/MortalCard/issues/13)。

舊 MortalGames.xlsx、ExcelDatas 資產／型別、遷移選單與 ExcelImporter 套件已移除。正式流程完全由 Unity 資產供應，不再支援舊 Excel 自動匯入或雙向同步；歷史資料可從 Git 追溯。

## 宣告式資料

卡牌配置主／子目標、普通效果、生命週期效果、屬性及形態規則。Buff 配置屬性、壽命、Session 與一般反應效果；CardBuff 另有卡片生命週期效果。領域規則見 [Card](https://github.com/SleepyMiniPond/MortalCard/wiki/Card)、[CardBuff](https://github.com/SleepyMiniPond/MortalCard/wiki/CardBuff)、[Player](https://github.com/SleepyMiniPond/MortalCard/wiki/Player)、[Character](https://github.com/SleepyMiniPond/MortalCard/wiki/Character)。

效果透過 [Target](https://github.com/SleepyMiniPond/MortalCard/wiki/Target)、[Value](https://github.com/SleepyMiniPond/MortalCard/wiki/Value)、[Condition](https://github.com/SleepyMiniPond/MortalCard/wiki/Condition) 組合描述對象、數值及資格。這些可執行資料仍會讀取 Runtime Context；GameData 與 GameModel 尚未拆成完全獨立的 assembly。

Property、LifeTime 與 Session Data 保存配置，對應實體由 [GameModel Factory](https://github.com/SleepyMiniPond/MortalCard/tree/main/Assets/Scripts/GameModel/Factory/) 建立；目前不是 Data 自帶 CreateEntity 的模式。

## 子選取配置

CardData.SubSelects 依清單順序宣告步驟。目前使用 ExistCardSelectionGroup 配置候選、動態需求數量及 CountRule；數量與不足行為集中於 [Target](https://github.com/SleepyMiniPond/MortalCard/wiki/Target#數量與候選不足)。CountRule 已取代 IsMustSelect，不保留舊欄位或相容讀取。

群組 ID 在同張卡內必須非空且唯一。候選或數量若引用 SubSelectedCardCollection，只能使用前面已宣告的 ExistCard 群組；效果中的引用也須對應本張卡的群組。Validator 檢查 ID、相依順序、CountRule、必要巢狀資料及可靜態求得的負數；動態求值與玩家結果合法性由 Runtime 查詢／提交驗證處理。

選取提示從 UI 本地化表使用 `CardSelection.{CardDataId}.{SubSelectionId}` 查詢，缺少專屬文字時使用 `CardSelection_Default`。資產不另存 PromptKey；新增專屬提示時，依這兩個 ID 加入文字表。具體製作與檢查見 [資產製作規範](https://github.com/SleepyMiniPond/MortalCard/wiki/GameData_Asset_Guidelines)。NewCard／NewPartialCard／NewEffect 的 Runtime 選取仍未接線。

動態合成使用 [CardCompositionData](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Card/CardCompositionData.cs)：

| 配置 | 責任 |
|---|---|
| CardTemplateSelectionGroup | TemplateCardDataIds 提供 Catalog 中的 Standard 模板 |
| CardEffectSelectionGroup | TemplateSelectionId 引用前面的模板群組；PoolsByTemplateId 對應各模板的選項池 |
| CardEffectOption | 穩定 Id、DescriptionKey、Effects、TriggeredEffects 及 DescriptionParameters |
| CreateComposedCardEffect | 引用 TemplateSelectionId，指定接收玩家及一般牌區目的地 |

輪數由 SubSelects 清單決定，每輪選一項；模板／效果群組的 OfferCount 必須明確設定正數，不預填數量。模板池必須完整，選項依 Id 排除此前選擇，不比較效果內容去重。候選不足及抽樣規則見 [Target](https://github.com/SleepyMiniPond/MortalCard/wiki/Target#逐步查詢與完整驗證)。選項內的子選取引用以成品模板為作用域，不以合成來源卡的群組替代。

DescriptionKey 與規則參數 RuleKey 使用 UI 本地化表。片段佔位沿用 `{:damage}` 格式；DescriptionParameters 的 Value 必須直接引用本選項普通或觸發效果中的 IIntegerValue，不另外配置數值副本。非純常數參數須提供 RuleKey。Validator 檢查描述鍵、佔位參數、保留名稱 cost／power 及來源綁定；文字是否完整表達時機、條件與效果仍需審閱。

## 效果與時機邊界

Card 與三種 Buff 共用已註冊的核心操作，但各來源有獨立 Registry。能序列化至某欄位不代表已有正式 Runtime 入口，允許範圍以 [Effect](https://github.com/SleepyMiniPond/MortalCard/wiki/Effect) 與 [Resolver 註冊](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Effect/EffectDataResolver.cs) 為準。

卡片生命週期的接線狀態集中記錄於 [Card](https://github.com/SleepyMiniPond/MortalCard/wiki/Card)。EffectPlayed 已接入 PlayCardEffect 的間接出牌流程；FormChanged 目前只走 CardData 專用入口，不能推論所有 CardBuff timing 都已生效。

共用列舉見 [GameEnum](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/GameEnum.cs)，卡牌列舉見 [CardEnum](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameData/Card/CardEnum.cs)；領域專用列舉亦存在於各模組，不在文件複製完整成員清單。
