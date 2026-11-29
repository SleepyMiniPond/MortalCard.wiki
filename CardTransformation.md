# 卡片形態系統

> 核對日期：2026-11-29

形態改變同一張卡的有效設計資料，不更換 Identity、區域或順序。有效形態優先順序固定為 External Override > Self Form > Base Form。

## Self Form

Base Form 來自原始 Instance 或 Runtime 建立時的 CardData。Self Transform 使用 Base Standard CardData 的規則，在指定 GameTiming 判斷條件；高 Priority 優先，相同時依配置順序，一次派送最多選一個操作。

Apply 目標須為 Standard CardData，Revert 只解除符合 TransformKey 的 Self Form；重複套用目前形態或無可還原狀態為 No-op。External Override 存在時暫停 Self Transform。

來源：[CardTransformRuleEvaluator](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Card/CardTransformRuleEvaluator.cs)、[CardEntity](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Card/CardEntity.cs)。

## External Override

Override 是單一可取代狀態，不是堆疊。不同的新 Override 取代舊狀態，解除後不恢復被取代的 Override；同 Key、同目標重複套用為 No-op。解除時核對狀態身份，舊排隊操作不會解除後來的新狀態。

Override 有自己的 Session 與解除規則。觀察 Action 只更新 Session，明確 Timing 派送才判斷解除。來源：[CardFormOverrideState](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Card/CardFormOverrideState.cs)、[TimingDispatchPlanner](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Effect/TimingDispatchPlanner.cs)。

## 操作結果與拒絕診斷

形態操作以 CardFormOperationResult 區分 Applied、Reverted、NoOp 與 Rejected。拒絕時的 Rejection 保存具名 [CardFormRejection](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Entity/Card/CardFormRejection.cs) 資料；需要輸出診斷時才讀取其 Message，不以任意字串表達原因或依文字判斷規則。缺少目標資料保留請求的 CardDataId，Override Layer 不一致保留狀態身份；成功與正常 No-op 不帶拒絕原因。

原因定義集中組裝繁體中文開發診斷，不代表玩家本地化文案。拒絕不因此改成例外，既有不修改狀態的行為保持不變；戰後持久化若無法解除 Override，專門例外直接保存同一種具型別原因。

## 屬性與 Buff

| 狀態 | CardData Property | Instance Property | CardBuff |
|---|---|---|---|
| Base／Self Form | 隨有效形態重建 | 保留並生效 | 使用 Base Layer |
| External Override | 使用 Override 資料 | 暫停對外生效 | 使用新的 Override Layer，凍結 Base |
| Override 解除 | 恢復目前 Self 或 Base | 恢復生效 | 丟棄 Override Layer，恢復 Base |

已失效 Layer 的排隊命令安全 No-op；PlayerBuff 不受此 Layer 切換限制。詳見 [CardBuff](https://github.com/SleepyMiniPond/MortalCard/wiki/CardBuff)。

## 事件與生命週期

> 以下為 T-025 已通過驗收的派送契約；主程式變更目前於 [PR #12](https://github.com/SleepyMiniPond/MortalCard/pull/12) 待審查／合併。

Self Apply、Self Revert、Override 套用／取代及解除，在操作成功且有效 CardData ID 改變時，各產生一次 CardFormChangedEvent 並派送一次 FormChanged。No-op、Rejected、已失效的解除請求及只變更狀態而未改變資料 ID 的操作不派送。不同 Key 的同 ID Override 替換仍會重建狀態與 Layer，但不觸發形態生命週期。

狀態切換完成後，先固定提供畫面使用的 CardInfo，再依共用 [CardTriggeredEffectDispatch](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Effect/CardTriggeredEffectDispatch.cs) 固定符合條件的新有效 CardData 效果與有效 CardBuff 效果，依此順序立即加入目前 Runner。形態事件先交付，再執行生命週期及其衍生事件，最後繼續原本的後續工作；每張卡在目前形態改變完成後才建立本次快照。

Override 套用後的新 Layer 初始為空，凍結的 Base Buff 不加入派送。解除後使用恢復的 Base Layer，丟棄的 Override Buff 不加入派送。CardData 效果執行期間新增 Buff 不補入本次名單；移除 Buff 或再次變形不重建已固定的效果名單，效果解析出的命令仍遵守各自的目標／Layer 失效規則。

FormChanged 保留 CardFormChangedAction，其 Source 包含卡片、前後資料 ID、Key 與 Cause；CardData 使用 CardTrigger，CardBuff 使用對應的 CardBuffTrigger。衍生 Context 沿用 ReactionOriginAction，不以形態 Action 覆蓋原始 GameTiming，也不憑空新增時機。此入口共用效果名單與排程實作，沒有改成一般 CardTriggeredTimingAction。

[CardFormQueueItems](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Effect/CardFormQueueItems.cs) 與 [Override Apply Handler](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/GameModel/Effect/Handlers/ApplyCardFormOverrideEffectCommandHandler.cs) 共用上述入口。所有形態衍生效果留在目前 Runner，繼承選取作用域及 ExecutionScope／Budget；連鎖變形不另開 Runner 重設預算。這不會額外派送 Drawed／Played，也不會重新判斷同次 Timing 的 Self Transform。

## Clone 與持久化

Clone 以來源當下有效 CardData 建立全新的 Base Form，不複製來源 Identity、Instance 關聯、Self／Override 狀態、Instance Property、Buff 或區域。

資料來源統一經 ICardDefinition.CopyForNewCard。有效定義為合成卡時，Clone 深複製普通／觸發效果與描述來源；有效定義為 Self／Override 時，Clone 以該形態的 Catalog 定義建立。原卡保留自己的底層合成定義，解除形態後恢復，不會把其他形態的效果永久追加到組成。

只有來源 Instance 相符的 Persistent Self Form 可收集為勝利 ChangeSet；BattleOnly 或已還原會清除持久形態，Override 不寫回。正常勝利操作與清理完成後，由 GameFlow 提交至跨戰鬥 Instance；磁碟存檔尚未實作，見 [Instance](https://github.com/SleepyMiniPond/MortalCard/wiki/Instance)。

## 畫面與驗證

卡片 View 依 Identity 查最新資料，拖曳中變形會重新驗證目標；詳情與焦點同步更新。見 [CardView](https://github.com/SleepyMiniPond/MortalCard/wiki/CardView)。

資料型別、目標、ReleaseRule 與 Session 引用由 [GameDataValidator](https://github.com/SleepyMiniPond/MortalCard/blob/main/Assets/Scripts/Editor/GameDataValidator.cs) 驗證。既有行為測試位於 [CardTransformation 測試](https://github.com/SleepyMiniPond/MortalCard/tree/main/Assets/Tests/EditMode/CardTransformation/)，歷史測試結果保留於 [歷史已完成任務彙整](https://github.com/SleepyMiniPond/MortalCard/issues/9)，不代表本次重新執行。Gameplay Prefab 的完整互動驗收仍有待補足。
