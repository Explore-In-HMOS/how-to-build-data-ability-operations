# How To Build Data Ability Operations

HarmonyOS smart watch codelab that writes a batch of health samples (timestamp, step count, heart rate) atomically into a local relational store and reports each sync state on a round-screen status page. A home page pushes "Sync Status" through `Navigation`; there "Sync now" inserts three sample rows in one RDB transaction, "Cross-device" runs the same batch behind an atomic-service readiness gate (`CompletionHandlerForAtomicService`), and "Clear" empties the table. States (Progress, Connected, Success, Failed, Mismatch) are shown in a matrix with the row total and a recommended sync interval. It is the Stage-model replacement for the FA-model `DataAbilityHelper.executeBatch`; nothing is actually sent to a phone. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` + `NavDestination` |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`relationalStore`), Ability Kit (`CompletionHandler`, `CompletionHandlerForAtomicService`, `openAtomicService`, `startAbility`), ArkUI (`display`), ArkTS (`util`), Basic Services Kit, Performance Analysis Kit, Core File Kit (backup template) |
| Permissions | `ohos.permission.DISTRIBUTED_DATASYNC` (declared; no code path requests or needs it) |
| Third-party packages | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home page, `Navigation` host, pushes `syncStatus` |
| `entry/src/main/ets/pages/SyncStatusMatrix.ets` | `NavDestination`: buttons, state matrix, row total; `DEMO_ATOMIC_APP_ID` |
| `entry/src/main/ets/health/HealthDataStore.ets` | RDB `health_sync.db`, table `health_metrics`; `batchInsertAtomic`, `rollbackBatch`, `totalRows`, `clearAll` |
| `entry/src/main/ets/health/HealthSyncBridge.ets` | Orchestrator: optional gate, atomic insert, retries with backoff, `SyncOutcome` |
| `entry/src/main/ets/health/RemoteReadinessGate.ets` | `gateOnAbility` (`CompletionHandler`) and `gateOnAtomicService` (`CompletionHandlerForAtomicService`) |
| `entry/src/main/ets/health/SyncIntervalAdvisor.ets` | Sync interval from the time of day |
| `entry/src/main/ets/common/SyncTypes.ets` | `SyncState`, `HealthMetric`, `SyncErrorCode`, `SyncError`, `RETRYABLE_CODES` |
| `entry/src/main/ets/common/ScreenMetrics.ets` | Round-screen safe width and inset from `display.getDefaultDisplaySync()` (fallback 233 vp) |
| `entry/src/main/ets/common/Logger.ets` | `hilog` wrapper |

## How a sync runs

- Each run gets a batch id from `util.generateRandomUUID`; every row is tagged with it in `sync_batch_id`.
- `batchInsertAtomic` wraps `batchInsert` in `beginTransaction`/`commit`; if the inserted count differs from the batch size it rolls back and throws `RESULT_COUNT_MISMATCH`, and the bridge also deletes by batch id.
- Retries (default 3 attempts, backoff 500 ms doubling, capped at 4 s, plus jitter) apply only to `RETRYABLE_CODES`; a mismatch is never retried.
- The gate times out after 6 s in the page (default 8 s). The "Cross-device" target `com.hmosdemos.wearable.phoneprovider` does not exist, so without your own atomic service it ends in Failed with `TARGET_NOT_READY`.
- `CompletionHandler` types are declaration-only: build them as typed object literals, never `extends` or `implements`.
- `SyncIntervalAdvisor` uses a time-of-day heuristic; the `usageStatistics` version mentioned in its comment and the README is not in the repo.

## Before it runs

- To test the gated path, replace `DEMO_ATOMIC_APP_ID` in `SyncStatusMatrix.ets` with the app id of a real atomic service.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (hvigor `modelVersion` 6.1.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator; the Previewer does not run the RDB and ability calls. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
