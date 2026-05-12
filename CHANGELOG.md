# push-receiver-kzs

本仓库在 [eneris/push-receiver](https://github.com/eneris/push-receiver) 等上游工作基础上维护，npm 包名为 **`push-receiver-kzs`**。

## 1.0.0

- 以 `push-receiver-kzs` 名称发布；文档与安装说明与包名一致。
- 行为与配置仍要求 `ClientConfig.firebase`、可选持久化 `credentials` / `persistentIds` 等（与上游 4.x 系 API 一致方向）。

## 上游变更摘要（供对照）

### 4.0.1-beta

#### Breaking changes

- New parameter `firebase` is now required in the config — used mainly for FCM installation.
- FCM `installation` data were added into the `fcm` part of `Credentials` (Firebase Install credentials). Token refresh remains TODO upstream.
- Removed the `logLevel` option and replaced it with `debug: boolean`.
- Moved send-test-message flow into a separate class `PushSender`.

#### Major changes

- HTTP client: `axios` replaced; this fork uses `node-fetch` for Node **>=16** compatibility.
- Added named exports `PushReceiver` and `PushSender` from package entry.

### 3.1.0

#### Minor changes

- Added automated heartbeat messages.
  - New option `heartbeatIntervalMs` (default: `5 * 60 * 1000`).
  - New events `ON_HEARTBEAT` — emitted when the socket receives ping or ack messages.

#### Patch changes

- Updated devDependencies.
