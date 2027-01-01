# KubeRay 找 bug 筆記

每天的焦點、審過的函式、結果與下一步。沒改動過的函式不重審。

## 2027-01-02

upstream master：`cb88054f4a4cdc3c9f1abee1780ca1cdadc6bd67`（和前兩天相同）

### 焦點與理由

`historyserver/pkg/eventserver/eventserver.go` 和 `historyserver/pkg/historyserver/router.go`

- 前一天排的下一個。`router.go` 12 個月被 6 個 fix commit 改過，`eventserver.go` 3 個；History Server 最近 45 天還有 fix 進來（5483、5527、5532、5665）。
- 能在這裡測：單元測試之外，還能用 pip 裝真的 Ray 收事件（見「環境」）。
- 密度數字沿用 2026-12-31 的統計，下次重算：2027-01-07。

### 審過的函式

- 整個檔案：`eventserver.go`、`router.go`、`reader.go`、`session_loader.go`、`clientmanager.go`、`timeline.go`、`cluster_status.go`、`eventcollector.go`、`log_event_reader.go`、`utils/filter.go`、`utils/utils.go`、`utils/tasksummary.go`、`eventserver/types` 的 task / actor / job / node
- 沒看：`session_processor.go`、`server.go`、`debug_state.go` 的解析、`logcollector/`、各 storage 後端、`types/log_event.go` 的後半

### 修好的 bug

1. 任務的 lifecycle 事件是 owner 和 executor 分開送的部分更新，重播順序不固定；`handleTaskLifecycleEvent` 無條件覆蓋 `RayErrorInfo`（還有 `IsDebuggerPaused`、`ActorReprName`），後到的事件會把錯誤清掉，FAILED 任務的 error_type / error_message 變成 null。
   - branch：`fix/historyserver-keep-task-error-info`
2. Actor 死因只讀 `actorDiedErrorContext`。建構子丟例外、runtime env 失敗、無法排程這三種的 exitDetail 都是空字串，live dashboard 卻看得到。
   - branch：`fix/historyserver-actor-exit-detail`

兩個都用真的 Ray 2.58.0 兩節點叢集送出的事件重現。v1.6.0、v1.7.0、v1.8.0 都有同樣的程式碼（只比對原始碼）。狀態：等使用者決定要不要送 upstream。

### 確認但未修

- GCS FT 開過之後關掉（移除 gcsFaultToleranceOptions），RayCluster 刪除時會停在 Terminating：fake client 確認 finalizer 沒人移除，而且不 requeue。沒用 envtest 驗證，`ENABLE_GCS_FT_REDIS_CLEANUP=false` 那條路只讀過程式碼。
  - 很可能就是 issue 4767（標題：KubeRay does not remove Ray Cluster finalizer in many cases），頁面仍讀不到。PR 5608 和 5671 的 diff 都沒處理這個情況。使用者確認 issue 內容之前不要做。

### 撞到別人的

- Ray C++ 寫的事件（timestamp 是數字、欄位叫 host_name / pid）被 `/events` 丟掉：PR 5570。只比對過 Ray 原始碼，沒有自己重現。

### 未確認的懷疑點（下次先看）

- `GetFilterableFieldValue` 只認得 `task_name`、`task_type`，Ray 的 state API 欄位是 `name`、`type`、`func_or_class_name`、`node_id` 等；`filter_keys=name` 看起來永遠回 0 筆，`!=` 則全部通過。Ray 前端只用 job_id 和 task_id，受影響的是 CLI / SDK。程式碼註解說目前只支援部分欄位，要先判斷是不是刻意的。
- Ray 的 ALIVE 事件已經帶 pid 和 port，History Server 只從死因拿 pid，所以還活著或其他死因的 actor pid 會是 0。沒有測。
- 只帶 `isDebuggerPaused`、沒有狀態轉換的 lifecycle 事件會被拒收。影響低。

### 誤判或刻意設計

- `a.StartTime` 在 actor 重啟後可能不是第一次 ALIVE：actor 事件都來自 GCS、依時間寫入，實際上不會亂序。
- OOM 死掉的 actor（`oomContext`）沒有 exitDetail：Ray 的 live dashboard 也不顯示，維持一致，沒有加。
- `/events` 用整數解析 timestamp：Ray 的 Python logger 寫的就是整數秒，沒問題。

### 環境

- `pip install "ray[default]==2.58.0"` 裝得起來。用 `ray.cluster_utils.Cluster` 開兩個節點，各自設 `RAY_DASHBOARD_AGGREGATOR_AGENT_EVENTS_EXPORT_ADDR` 指到本機的 HTTP server，就能收到真的事件餵給 History Server。約 1 分鐘，很值得重用。
- 這次沒有 `add_repo` 工具，但 fork 已經有權限，clone 和 push 都正常。
- WebFetch 只能讀 WebSearch 找到的網址；直接給的網址會等授權 5 到 7 分鐘後逾時，不要試。
- 讀不到的頁面：issue 4767、PR 5570（各試兩次，都被限流）。

### 下一個要掃的

1. 上面的 filter 懷疑點
2. `logcollector/collector.go`（4 次）和 `historyserver/cmd/collector/main.go`（4 次）
3. `batchscheduler/volcano/volcano_scheduler.go`（4 次），和 yunikorn、kai、scheduler-plugins 對照；YuniKorn 加 clusterSelector 的 panic 已有 issue 5703
4. `kubectl-plugin/pkg/cmd/job/job_submit.go`（先看 PR 5705）

## 2027-01-01

upstream master：`cb88054f4a4cdc3c9f1abee1780ca1cdadc6bd67`（和前一天相同）

### 焦點與理由

`ray-operator/controllers/ray/raycronjob_controller.go` 和 `ray-operator/controllers/ray/utils/validation.go`

- 前一天排的下一個就是 RayCronJob；`validation.go` 12 個月被 4 個 fix commit 改過，2026-11-03 剛替 RayCronJob 的 jobTemplate 加了 metadata。
- 另外比對四個 controller 處理刪除與驗證的順序。

### 審過的函式

- 整個檔案：`raycronjob_controller.go`、`utils/validation.go`、`pkg/webhooks/v1` 的 raycluster / rayjob / rayservice webhook（沒看 label_refs 和 pod webhook）
- 只讀開頭：`rayClusterReconcile` 到刪除處理為止、`RayJobReconciler.Reconcile` 到驗證為止

### 修好的 bug

1. foreground 刪除中的 RayCronJob，排程時間到了還會再建 RayJob（沒檢查 DeletionTimestamp）。
   - branch：`fix/raycronjob-skip-when-deleting`
   - v1.6.0 到 v1.8.0 都有（只比對原始碼）。
2. `ValidateRayCronJobSpec` 沒檢查名稱是不是 DNS1035 label，也沒把 jobTemplate 的 annotation 帶進驗證。結果：`2h-report` 這種名稱每次都建出 ValidationFailed 的 RayJob；用 `ray.io/ft-enabled` annotation 開 GCS FT 的 template 被誤擋。
   - branch：`fix/raycronjob-validate-template-metadata`

兩個都在 fake client 和 envtest（kube-apiserver 1.37）重現。狀態：等使用者決定要不要送 upstream。RayCronJob 是 alpha，feature gate 預設關閉。

### 確認但未修

- 開了 Redis GCS FT 的 RayCluster，spec 改成無效後刪除，會永遠停在 Terminating：`rayClusterReconcile` 先驗證就 return，走不到移除 finalizer 的程式碼，5 分鐘逾時也救不了。RayJob 和 RayService 是先處理刪除再驗證。fake client 和 envtest 都重現。
  - 沒修的原因：PR 5671（最後 commit 2026-12-22）只替 externalIPs 這一種無效 spec 放行刪除，並有測試要求其他無效 spec 仍然擋住，要由維護者決定。issue 4678 和 4767 標題很像，但頁面讀不到。
  - 使用者讀過這三頁、確認沒有重複之後才做。

### 撞到別人的

- RayCronJob 恢復後把錯過的排程全部補跑、`0 0 30 2 *` 這種永遠不會到的排程會立刻建一個 RayJob：issue 5662、PR 5664 都已經處理（只讀過程式碼和 PR 的 diff，沒有自己重現）。

### 2026-12-31 的懷疑點，處理結果

- `cleanUpRayClusterInstance` 重複送 Delete 和 event：屬實，但只是多餘的 API 呼叫，不值得送，結案。
- `RayClusterDeletionTimestamps` 只增不減：確認程式碼裡只有 Set 和 Get，影響極低，結案。
- incremental upgrade 改成 NewCluster 後再 suspend：fake client 確認 Suspended=True、訊息說全部刪完，但 Gateway 和 HTTPRoute 還在。PR 5676（2026-12-30 還在更新）正在改同一段，不碰；它合併後可以再看一次。
- Suspended 時套用無效 spec 再修好，Ready 留在 ValidationFailed：fake client 確認。只影響顯示，和 `fix/rayservice-stale-validation-failed` 同一類，結案。
- InitializingTimeout 後套用無效 spec 再修好，會離開終止狀態：fake client 確認 reason 被 ValidationFailed 蓋掉、reconcile 繼續往下走。影響低，結案。

### 未確認的懷疑點（下次先看）

- GCS FT 開過之後再關掉（移除 gcsFaultToleranceOptions 或 annotation），或把 `ENABLE_GCS_FT_REDIS_CLEANUP` 改成 false，已經加上的 finalizer 看起來不會被移除，RayCluster 可能也會卡在 Terminating。只讀過程式碼，沒有測；很可能就是 issue 4767，先讀那個 issue。
- 升級 operator 或關閉 feature gate 讓既有 spec 變成無效時，會不會也卡住刪除。沒有測，和上面「確認但未修」同一個根因。

### 誤判或刻意設計

- `maxSurgePercent` 是 nil 時 `ValidateClusterUpgradeOptions` 會解參考：CRD 有預設值 100，實際上不會是 nil。
- RayCronJob 的 `RequeueAfter` 算出負值時不會 requeue：status 更新會再觸發一次 reconcile，所以不會停住。

### 環境

- 使用者的 repo 在工作目錄裡已經 clone 好，但是是 shallow：先 `git fetch --unshallow --filter=blob:none origin`。
- 機器上已經有 golangci-lint 2.14.0，可以用：在暫時的 worktree 把 go.mod 換成有 replace 的版本，再加 `--new-from-rev=upstream/master`，跑完還原。
- 沒有 `run_in_background`，長測試用 nohup。
- PR refs 抓到 3900 號（1256 個）也只要幾秒。查重除了看標題，也要 grep diff 內容：PR 5671 就是這樣才發現的。
- 讀不到的頁面：issue 4678、4767、5662，PR 5664、5608（各兩次），PR 5671（等待授權逾時）。`https://github.com/ray-project/kuberay/issues` 的清單頁讀得到。

### 下一個要掃的

1. `historyserver/pkg/historyserver/router.go`（6 次）和 `pkg/eventserver/eventserver.go`（3 次）
2. `batchscheduler/volcano/volcano_scheduler.go`（4 次），和 yunikorn、kai、scheduler-plugins 對照；YuniKorn 加 clusterSelector 的 panic 已有 issue 5703
3. `kubectl-plugin/pkg/cmd/job/job_submit.go`（先看 PR 5705）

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

### 誤判或刻意設計

- `modifyRayCluster` 會用 goal spec 蓋掉 autoscaler 調過的 replicas：程式碼裡已有 TODO，屬於已知限制。
- `reconcileServices` 不同步 Service 的 spec 變更：註解寫明只在 RayCluster 切換時更新。
- 用 `git diff $(git merge-base ...)` 查 PR 5466 時看起來和我的修改一樣，其實是該 PR 沒有 merge-base，比到了工作目錄。之後查重要先確認 merge-base 不是空的。

### 環境

- golangci-lint 裝不起來（有一個 module 要從被擋的 storage.googleapis.com 下載），改用 staticcheck 和 go vet。
- envtest 的 RayService 測試約 100 秒：`-run TestAPIs -ginkgo.focus "RayService env tests"`。
- GitHub issue 頁常被限流：5681 和 4138 各試兩次都讀不到。
