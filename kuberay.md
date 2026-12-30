# KubeRay 找 bug 筆記

每天的焦點、審過的函式、結果與下一步。沒改動過的函式不重審。

## 2026-12-31

upstream master：`cb88054f4a4cdc3c9f1abee1780ca1cdadc6bd67`

### 焦點與理由

`ray-operator/controllers/ray/rayservice_controller.go`

- 12 個月內被 fix commit 改過 5 次；檔案 2404 行，提供線上服務，出錯的影響大。
- `rayjob_controller.go`（9 次）和 `raycluster_controller.go`（7 次）目前有十幾個未合併 PR 在改，先避開。
- 能用 fake client 和 envtest 重現。

今天的 bug 密度（75 個 fix commit）：rayjob_controller 9、raycluster_controller 7、historyserver router 6、utils/util 5、utils/constant 5、rayservice_controller 5、utils/validation 4、volcano_scheduler 4、logcollector/collector 4。下次重算：2027-01-07。

### 審過的函式（整個檔案都讀過）

- 細看並測過：`Reconcile`、`updateHeadPodServeLabel`、`calculateStatus`、`calculateConditions`、`markFailedOnInitializingTimeout`、`shouldPrepareNewCluster`、`reconcileRayCluster`、`cleanUpRayClusterInstance`
- 只讀過：`handleSuspend`、`deleteRayServiceOwnedResources`、`reconcileServices`、`reconcileServe`、`modifyRayCluster`、`constructRayClusterForRayService`、`isClusterSpecHashEqual`、incremental upgrade 相關（`reconcileGateway`、`reconcileHTTPRoute`、`calculateTrafficRoutedPercent`、`reconcileServeTargetCapacity`、`applyServeTargetCapacity`、`reconcileRollbackState`）

### 修好的 bug

1. head Pod 建不出來時，RayService 停在 `found 0 head`：不理會修正後的 spec，`ray.io/initializing-timeout` 也不觸發。
   - branch：`fix/rayservice-missing-head-pod`
   - v1.3.0 到 v1.8.0 都有同樣的程式碼（只比對原始碼，沒有在舊版上執行）。
2. 驗證失敗後把 spec 修好，Ready 仍停在 `ValidationFailed`，timeout 不觸發，`UpgradeInProgress` 變成 Unknown 並叫使用者開 issue。
   - branch：`fix/rayservice-stale-validation-failed`

兩個都在 fake client 和 envtest（真的 kube-apiserver 1.37）重現。狀態：等使用者決定要不要送 upstream。

### 撞到別人的

- operator 在 incremental upgrade 途中重啟，快取遺失，`applyServeTargetCapacity` 會退回用新的 serveConfigV2 套到舊 cluster。PR 4718（標題 Skip ServeConfigV2 for active cluster on cache miss during upgrade）改同一件事，沒有合併；頁面讀不到，不知道是開著還是關閉。沒有自己重現。
- incremental upgrade 時 active cluster 整個消失會 panic：PR 5548（讀到的頁面是 2026-11-16 的副本，當時 open）。

### 未確認的懷疑點（下次先看）

- `cleanUpRayClusterInstance` 不檢查 RayCluster 的 DeletionTimestamp：RayCluster 被自己的 finalizer（例如 GCS FT Redis 清理）擋住時，每次 reconcile 都再送一次 Delete 並發一次 `DeletedRayCluster` event。fake client 跑 5 次得到 5 個 event；`deleteRayServiceOwnedResources` 有檢查。影響偏低，只搜過一組關鍵字，還沒完整查重。
- `RayClusterDeletionTimestamps` 只有 Set 和 Get，從不刪除，operator 跑久了會慢慢變大。影響很低，沒有測。
- suspend 時 spec 不再是 incremental upgrade（改了 upgradeStrategy）的話，`deleteRayServiceOwnedResources` 會跳過 Gateway 和 HTTPRoute。沒有測，要先確認能不能改 strategy。
- Suspended 狀態下套用無效 spec 再修好，Ready 會留在 `ValidationFailed`，直到 resume。沒有測；今天的修補沒有處理。
- 已經 `InitializingTimeout`（文件說是終止狀態）的 RayService，套用無效 spec 再修好會離開終止狀態。沒有測。

### 誤判或刻意設計

- `modifyRayCluster` 會用 goal spec 蓋掉 autoscaler 調過的 replicas：程式碼裡已有 TODO，屬於已知限制。
- `reconcileServices` 不同步 Service 的 spec 變更：註解寫明只在 RayCluster 切換時更新。
- 用 `git diff $(git merge-base ...)` 查 PR 5466 時看起來和我的修改一樣，其實是該 PR 沒有 merge-base，比到了工作目錄。之後查重要先確認 merge-base 不是空的。

### 環境

- golangci-lint 裝不起來（有一個 module 要從被擋的 storage.googleapis.com 下載），改用 staticcheck 和 go vet。
- envtest 的 RayService 測試約 100 秒：`-run TestAPIs -ginkgo.focus "RayService env tests"`。
- GitHub issue 頁常被限流：5681 和 4138 各試兩次都讀不到。

### 下一個要掃的

1. `raycronjob_controller.go`（224 行，重複觸發、時區；先看 PR 5664）
2. `utils/validation.go` 與 webhook、controller 的不一致
3. `historyserver/pkg/historyserver/router.go`（6 次）
