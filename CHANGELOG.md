## 1.0.0

* 首个稳定版发布；采用 MIT 许可证（Copyright (c) 2026 chensg）。
* Android on-premise 平台实现定型：Pigeon Host API 对接 `TTLockOnPremise.aar`。
* 实现 `TTUpgradeHostApi` 与升级 EventChannel；本分支支持锁/网关固件包 DFU 以及水电表/键盘 DeviceDfu（无网络版锁/网关 DFU）。
* 升级进度流在 `Stream` 取消（`onCancel`）时中止；无显式 `stop*`。
* 修复同通道二次监听拆掉首路升级会话等问题；文档覆盖 On-Premise AAR 放置与 Nordic DFU / OkHttp 依赖。

## 0.0.3

* Android on-premise platform implementation wiring Pigeon Host APIs to `TTLockOnPremise.aar`.
* Implements `TTUpgradeHostApi` and upgrade EventChannels; lock/gateway package DFU plus water meter / electric meter / keypad DeviceDfu paths available on this branch (network lock/gateway DFU not built).
* Upgrade progress streams abort on subscription cancel (`onCancel`); no explicit `stop*` APIs.
* Fixes second listener on the same channel tearing down the first upgrade session.
* Documents On-Premise AAR placement and Nordic DFU / OkHttp deps required by flatDir AARs.
* Points parent-plugin docs at `ttlock_flutter_plus`.
