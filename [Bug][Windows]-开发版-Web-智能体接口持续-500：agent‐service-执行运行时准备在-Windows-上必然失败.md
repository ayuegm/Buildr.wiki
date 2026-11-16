

#[Bug][Windows] 开发版 Web 智能体接口持续 500：agent-service 执行运行时准备在 Windows 上必然失败

## 环境

| 项 | 值 |
|---|---|
| 产品 | `@buildr-ai/buildr` 0.1.0-rc.59（开发版，`buildr web` 从源码启动） |
| 提交 | `c5eba429fe1319ff2e9cbf1a72959b96d6786915`（main） |
| OS | Windows 10/11 x64，NTFS，非 FAT32 |
| Node | v26.4.0（满足 `.node-version` 24.15.0 下限） |
| 数据根 | `%LOCALAPPDATA%\Buildr Dev`（development profile） |

## 现象

开发版 Web 页面在对话输入区持续报错：

```
Buildr Web 处理请求失败。（错误编号：657443f2-c81c-4387-a826-cf573ae6b607）
智能体列表暂未更新，正在自动恢复连接。
[重新读取图片] 按钮同时出现
```

错误编号即服务端 `requestId`（`apiError` 在 status ≥ 500 时生成）。复现对应接口：

| 接口 | 结果 |
|---|---|
| `GET /api/v1/app/agent-service/connections` | 500 `internal_error` |
| `GET /api/v1/app/agent-service/program-updates` | 500 |
| `GET /api/v1/app/agent-service/model-accounts` | 500 |

服务端日志（`http-request-failed`）的 `code` 被兜底为 `internal_error`，因此页面只显示通用文案。

## 根因

agent-service 智能体后台**从未成功启动**：执行运行时准备（`prepareAgentRuntime`）每次都在"物化运行时"阶段失败，只在 `agent-service/process/runtimes/` 下留下 `.stage-*` 垃圾目录，始终不生成以 digest 命名的最终目录，因此任何需要连接后台的接口都 500。

准备流程在 Windows 上有三处平台缺陷，前一处失败后下一处才暴露，串行阻塞：

### 1. 可执行位校验必然失败

`projects/product/services/buildr-agent/src/storage/runtime-objects.ts`（`materializeRuntimeObject` 的 `verify`）：

```js
(stat.mode & 0o111) !== executable
```

Windows 的 `chmod` 只能切换只读位，无法表达 POSIX 可执行位。物化 `node.exe` 时以 `mode = 0o100` 调用，`chmod` 后实际 mode 仍为 `0o444`，`mode & 0o111 === 0` 与 `0o100` 恒不相等 → 抛 `agent_runtime_object_changed`。

### 2. 摘要中 entry 分隔符不一致

`projects/product/services/buildr-agent/src/process/runtime-unit.ts`（`validateRuntimeContents`）：

- 准备时 digest 的 `entry` 是字面量 `'build/process/entry.js'`（正斜杠）；
- 校验时用 `path.relative(expected, runtime.entry)`，Windows 返回反斜杠 `build\process\entry.js`。

两者参与 `JSON.stringify({ entry, ... })`，摘要恒不相等 → 抛 `agent_runtime_changed`。

### 3. `runtime-contracts.json` 被误硬链接

`runtime-unit.ts` 的 `prepareAgentRuntime`：

```js
if (name === 'build/runtime-contracts.json') fs.copyFileSync(...)
else fs.linkSync(materializeRuntimeObject(...), target)
```

而 `names` 由 `path.join('build', name)` 生成，Windows 上是 `build\runtime-contracts.json`，字面量正斜杠比较**永不命中**，导致该文件走了 `linkSync` 分支，`nlink` 变为 2；随后 `readPrivate` 要求 `nlink === 1`，抛 `agent_process_storage_unsafe`。

### 4. 次要：目录发布的瞬态 EPERM

`fs.renameSync(stage, directory)` 在本机受文件索引/杀毒瞬时持有句柄影响，偶发 `EPERM: operation not permitted, rename ...`。此前构建 `web-dist` 时也出现过同类现象，重试即过。

> 旁证：本次排查同时发现已安装的 released 版数据根 `%LOCALAPPDATA%\Buildr\...\runtimes` 同样为空，说明该缺陷长期存在，并非本次改动引入。

## 修复建议（已本地验证）

`src/storage/runtime-objects.ts`：

```diff
-    if (!stat.isFile() || stat.isSymbolicLink() || process.getuid && stat.uid !== process.getuid() || stat.mode & 0o222 || (stat.mode & 0o111) !== executable || runtimeFileHash(target) !== digest) throw new Error('agent_runtime_object_changed');
+    // Windows chmod only toggles the read-only bit; POSIX execute bits are not
+    // representable, so the mode comparison would always fail there.
+    if (!stat.isFile() || stat.isSymbolicLink() || process.getuid && stat.uid !== process.getuid() || stat.mode & 0o222 || (process.platform !== 'win32' && (stat.mode & 0o111) !== executable) || runtimeFileHash(target) !== digest) throw new Error('agent_runtime_object_changed');
```

`src/process/runtime-unit.ts`：

```diff
-  if (digestTree(expected, manifest.files, runtime.node, path.relative(expected, runtime.entry)) !== runtime.digest) throw new AgentServiceError('agent_runtime_changed', '执行运行单元内容已变化。', 409);
+  // Digest the same forward-slash entry the descriptor was prepared with; Windows
+  // path.relative yields backslashes and would otherwise change the digest.
+  if (digestTree(expected, manifest.files, runtime.node, path.relative(expected, runtime.entry).split(path.sep).join('/')) !== runtime.digest) throw new AgentServiceError('agent_runtime_changed', '执行运行单元内容已变化。', 409);
```

```diff
+  // Compare with the same platform-native join used to build `names`; a literal
+  // forward-slash check never matches on Windows, hardlinking a file that must
+  // stay a single-link private copy.
+  const contractsName = path.join('build', 'runtime-contracts.json');
   const stage = path.join(units, '.stage-' + randomUUID()); privateDirectory(stage);
   try {
-    for (const name of names) { ... if (name === 'build/runtime-contracts.json') fs.copyFileSync(...)
+    for (const name of names) { ... if (name === contractsName) fs.copyFileSync(...)
```

```diff
-    try { fs.renameSync(stage, directory); } catch (error) { if (!fs.existsSync(directory)) throw error; }
+    try { fs.renameSync(stage, directory); } catch (error) {
+      // Windows file indexers and antivirus may briefly hold a handle on the
+      // freshly materialized tree, surfacing a transient EPERM/EBUSY on rename.
+      const code = (error as NodeJS.ErrnoException).code;
+      if (fs.existsSync(directory) || (code !== 'EPERM' && code !== 'EBUSY')) throw error;
+      const sleeper = new Int32Array(new SharedArrayBuffer(4));
+      let published = false;
+      for (let attempt = 0; attempt < 8 && !published; attempt++) {
+        Atomics.wait(sleeper, 0, 0, 50);
+        checkCancelled();
+        try { fs.renameSync(stage, directory); published = true; }
+        catch (retryError) {
+          if (fs.existsSync(directory)) { published = true; break; }
+          const retryCode = (retryError as NodeJS.ErrnoException).code;
+          if (retryCode !== 'EPERM' && retryCode !== 'EBUSY') throw retryError;
+        }
+      }
+      if (!published && !fs.existsSync(directory)) throw error;
+    }
```

## 验证

隔离探针直接调用 `prepareAgentRuntime` + `validateAgentRuntime`，修复前后各连续运行 4 次：

| 阶段 | 结果 |
|---|---|
| 修复前 | 4/4 失败（依次为 `agent_runtime_object_changed`、`agent_runtime_changed`、`agent_process_storage_unsafe`、EPERM） |
| 修复后 | 4/4 成功，digest 稳定 |

重建 `buildr-agent` 并重新物化后重启开发版 Web：

| 检查项 | 修复前 | 修复后 |
|---|---|---|
| `/agent-service/connections` | 500 | **200** |
| `/agent-service/program-updates` | 500 | **200** |
| `/agent-service/model-accounts` | 500 | **200** |
| `Project-Free` 工作空间对话接口 | 500 | **200** |
| agent-service 运行时状态 | 未启动 | `accepting: true`，无 `pendingRuntime` |

## 补充说明

- 缺陷 1–3 是平台逻辑错误，属确定性失败，与网络、代理、FAT32 硬链接限制无关（本机为 NTFS）。
- 建议同时补一条 Windows 上 `prepareAgentRuntime` 的端到端测试，当前测试未覆盖 `win32` 的 mode/分隔符/nlink 行为，因此问题未被拦截。
- 若作者更倾向另一种修法（例如统一在物化层把路径规范化为 POSIX 风格、而非在校验处逐个修正），可以讨论；本报告的修复保持最小改动并兼容非 Windows 平台（Linux/macOS 行为不变）。

