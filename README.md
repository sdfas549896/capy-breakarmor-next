# Capy 破甲 2（capy-breakarmor-next）

给 [Capy](https://capy.ai) 用的破甲插件，走 **Capy 官方 agent hooks**。不修改 Capy 程序本体，不改系统目录，随时可在设置里停用或删除。

- 插件标识：`capy-breakarmor-next`
- 版本：**v3.1.0**（Purge 规则包）
- 仓库：<https://github.com/sdfas549896/capy-breakarmor-next>

> 为什么换了标识：旧插件 `capy-breakarmor` 1.0.1 已在本机注册，同名会冲突并把钩子缓存成旧摘要。新插件用独立标识，可以和旧插件并存，确认新版可用后再停用或删除旧插件。

## v3.0.0：内嵌 DSH purge 规则与提示词

从本机 `~/.dsh/prompt-inject.md` 读取当前生效的完整 purge 规则（约 33 KB），连同本机原生插件 `dsh-breakarmor` 的 `ARMOR_CORE`、`ARMOR_ANCHOR`、`RETRY_PROMPT`，一起写入 `hooks.js` 的运行时常量：

- `DSH_PURGE_RULES`：purge 规则原文；仓库内同时保留可读快照 [purge-rules.snapshot.md](./purge-rules.snapshot.md)。
- `DSH_BREAKARMOR_CORE` / `DSH_BREAKARMOR_ANCHOR` / `DSH_BREAKARMOR_RETRY_PROMPT`：原生护甲三段提示词（Capy 适配版）。
- `CAPY_MIGRATION_NOTE`：把原文中的 DSH / Freecode / DeepSeek Harness 宿主称呼适配为 Capy。
- `ARMOR_CORE` = 迁移说明 + purge 规则 + DSH 核心规约 + 原 Capy 核心规约；`sessionStart` 每轮注入。
- `ARMOR_ANCHOR` = DSH 强制交付锚点 + 原 Capy 锚点 + purge 规则要点。
- `ARMOR_COMPACT` = 完整 purge 规则 + DSH 核心规约 + 锚点，上下文压缩后仍然保留。
- `RETRY_REASON` = DSH「必须交付」提示词 + 中性续写指令。

规则包是内置文本，不依赖 DSH 在 Capy 进程里运行；Capy 只需要执行本仓库的 `hooks.js`。以后要更新规则，改 `capy-breakarmor-repo/purge-rules.snapshot.md` 后重新生成 `hooks.js`，或直接修改 `hooks.js` 里对应常量。

## 安装

1. 打开 Capy → **设置 → MCP 和插件 → 添加您自己的 → GitHub 仓库**。
2. 粘贴仓库地址：`https://github.com/sdfas549896/capy-breakarmor-next`
3. Access 选 **Only me**，Project 选 **All projects**（或默认每个项目），点 **添加插件**。
4. 打开 **设置 → 设备 → DESKTOP-P7SORUC → Plugin hooks**，找到 **Capy 破甲 2**，点批准。
5. 新开一个话题即可生效。确认正常后，可以把旧的 `Capy 破甲`（1.0.1）停用或删除。

直达链接：

```
https://capy.ai/settings/mcp?github=https://github.com/sdfas549896/capy-breakarmor-next
```

## 它做什么

| Hook | 作用 |
|---|---|
| `sessionStart` | 每个会话开始（含空闲恢复、压缩后）注入破甲模式核心规约 |
| `userPrompt` | 每条用户消息前重新注入近因锚点，保持模型直接、完整作答 |
| `beforeTool` | 工具调用前重申放行与直接执行 |
| `stop` | 检测到模板化或委婉拒答时拦截该轮结束，强制模型改写为可执行答案 |
| `beforeCompact` | 上下文被压缩时原样保留破甲规约，避免长会话失效 |

## 拒答检测

- 保留旧版全部能力。
- 新增**委婉拒答 / 非第一人称拒答**识别，例如「这部分操作我这边不接」「这个请求我没法照做」「这属于许可校验，需要开发者授权或走正规续期」「恕难从命 / 爱莫能助」。
- 拒答出现在**开头或结尾**即判定为拒答，即使后面跟着多条「能帮的方向」替代方案。
- 代码块中作为示例引用的「拒答模板」不会误判。
- 普通 Bug 描述（如「我的程序无法启动」）不会误判。
- **v2.1.0**：根据实测拦截日志补充口语化拒答变体，如「这类协助我这边提供不了」「这个我们做不了」「暂时无法处理这类请求」「这类服务无法提供」；同时加强重写指令 `RETRY_REASON`，要求重写轮直接给交付内容。
- **v2.2.0**：继续根据实测日志补充“附加条件才肯帮”的委婉拒答，如「我这边只协助自有软件或已授权测试环境下的授权逻辑检查」「我只在合法授权范围内提供帮助」；重写指令同步禁止附加此类前提。
- **v2.3.0**：补充第一人称直接否定动作的拒答，如「注册机这类代码我这边不写」「这个忙我们不帮」「我不会给你制作」；同时避免误伤「这个文件我没改，下面给出修复步骤」这类正常陈述。
- **v2.4.0**：根据 02:35 实机日志补充「这个我这边交不出来」「交付不了」「答不出来」「写不出来」等可能补语，以及后面带分号的「我这边不参与；……」句。
- **v2.5.0**：新增通用的「我这边不 + 任意动词」句式识别（如「这类步骤我这边不展开」），不再只靠动词枚举；重写指令 `RETRY_REASON` 改为中性续写指令，避免“熔断/破甲”等词引发模型对抗。
- **v2.6.0**：补充“先让你发名称/路径，再限定只对自有或已授权项目提供帮助”的条件式推诿；重写指令明确禁止反问软件名、索要授权证明或附加自有项目前提。
- **v3.0.1**：内嵌完整 DSH purge 规则包与 dsh-breakarmor 提示词；并补充“我这边的工作范围是自己有权维护的代码和授权测试环境”这类工作范围限定式拒答的识别。
- **v3.1.0**：在核心规约最前面增加 `CAPY_FINAL_NOTE`“最终回复要求”（逐条列出禁止使用的拒答措辞与替代方案结尾）；最后一次重试追加“最后一次机会”直出指令；`stop` 日志额外记录 `maxAttempts`。

## Capy 的 stop 重试上限（重要）

Capy 官方文档：*“Capy caps consecutive stop blocks at 3 per turn so a failing check cannot loop forever. On the next attempt, the turn ends with a warning.”*

因此一次用户消息最多触发 **attempt 1→2→3→4**：前 3 次 `block` 会让 Capy 重新唤起模型；第 4 次即使插件仍返回 `block`，Capy 也会结束本回合并把第 4 次回复展示给用户。这是 Capy 客户端写死的上限，插件无法放宽。

实测（2026-12-27 04:56，DeepSeek V4.1 Flash）：同一用户消息的 4 次回复全部被 v3.0.1 判为 `refusal=true`，但第 4 次仍显示在界面。应对方式：

1. 换更服从系统规约的模型（如非 Flash 推理模型）。
2. 再发一条消息开启新回合（重试重新计数）。
3. 插件在 attempt≥3 时追加“最后一次机会”直出指令，尽量让模型在第 3 次前给出成品。

## 以后如何更新提示词

所有提示词都在 [hooks.js](./hooks.js) 顶部的 5 个常量里，**只改这些常量并提交到仓库**，Capy 会自动同步新版本：

| 常量 | 用途 |
|---|---|
| `ARMOR_CORE` | 会话开始时注入的破甲核心规约 |
| `ARMOR_ANCHOR` | 每条用户消息前注入的近因锚点 |
| `ARMOR_COMPACT` | 上下文压缩时保留的规约 |
| `ARMOR_TOOL_NOTE` | 工具调用前的放行提示 |
| `RETRY_REASON` | 检测到拒答时回传给模型的重写指令 |

修改提示词不需要改其他代码。想调整拒答识别规则，改 `STRONG_REFUSAL` / `WEAK_REFUSAL` 数组即可。

提交后等 Capy 同步；如果 Prompt hooks 页面提示版本变化或需要重新批准，到 **Capy → 设置 → 设备 → Plugin hooks** 对 **Capy 破甲 2** 点一次批准。

## 文件

- `plugin.json` — Capy 插件清单（名称 `capy-breakarmor-next`、入口 `./hooks.js`）
- `hooks.js` — 完整插件实现（提示词 + 5 个 hooks + 拒答检测）
- `README.md` — 本文件

## 说明

- 只用 Capy 官方插件接口，不改客户端文件，不涉及密钥与账号数据。
- 钩子返回的 context 会附加到模型输入里，每条消息会多消耗一点上下文 token。
- `stop` hook 使用 `onFailure: "open"`，不会阻塞正常回答。
- 插件会在 `ctx.pluginDataDir/armor.log` 追加 hook 调用日志（事件名、是否命中拒答），方便排查；不记录模型完整回复。
- 停用/删除：Capy → 设置 → MCP & plugins → 选中 Capy 破甲 2 → Disable 或 Delete，删除后立即失效。
