---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 自动模式分类器请求费用

> 解决 Claude Code 自动模式通知提示此会话不符合条件的问题：它的含义、为什么出现，以及该怎么做。

在[自动模式](https://code.claude.com/docs/zh-CN/permission-modes.md#eliminate-prompts-with-auto-mode)下，分类器会在 shell 命令和网络请求等操作运行之前对其进行检查。在[已启用服务器端检查](https://code.claude.com/docs/zh-CN/permission-modes.md#server-side-classifier-review)的情况下，服务器会将其中大部分检查作为会话自身模型请求的一部分来执行。

此通知表示服务器的检查未能作用于您的会话，因此 Claude Code 改为自行发起分类器请求：

```text theme={null}
We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible.
```

这些请求会计入您账户的 token 用量，除非 [API 已停止接受这些请求](#stop-approval-prompts-behind-a-gateway)。出现此提示时，Claude Code 会暂停它将以这种方式检查的第一个操作，直到您作出回应。自动模式会继续正常工作，其分类器请求的计费方式与之前相同，除非 [API 已停止接受这些请求](#stop-approval-prompts-behind-a-gateway)。

最常见的原因是 Claude Code 与 API 之间存在 LLM 网关或代理；当 Claude Code 能够识别出该网关或代理时，通知中会指明其名称。按 **Enter** 继续。如果原因是网关，请参阅[使会话符合条件](#make-the-session-eligible)，以避免该通知在新会话中出现。

## 响应通知

该通知会保持操作处于待处理状态，直到您回答：

* **Enter** 表示继续：被暂停的操作以及会话的其余部分将使用 Claude Code 自身的分类器请求，并像以前一样按 token 用量计费，除非 [API 已停止接受这些请求](#stop-approval-prompts-behind-a-gateway)。该通知在此会话中不会再次出现。如果通知中指明了网关，确认后该通知在此计算机上 24 小时内不会再次出现。如果未指明网关，则下次会话回退时通知会再次出现。
* **Esc** 或 **Ctrl+C** 取消：保持的操作不会运行，当前轮次停止，会话仍处于自动模式。没有任何内容被记住，所以通知会在下一个检查的操作之前再次出现。
* 若要改为停止使用自动模式，请在您回答后使用 `Shift+Tab` 切换权限模式。

当通知无法等待回答时（例如在[非交互模式](https://code.claude.com/docs/zh-CN/headless.md)中），会话将继续以自动模式运行。在 v2.1.337 或更高版本中，如果 [API 已停止接受 Claude Code 自身的分类器请求](#stop-approval-prompts-behind-a-gateway)，Claude Code 可能会拒绝自动模式本应检查的操作。

使用 `-p` 时，请在 stderr 中查找通知的文本。在 `stream-json` 输出中，该通知是一条 `system` 警告消息，Agent SDK 应用程序可以从消息流中读取该消息。在您确认指明了网关的通知后，Claude Code 可以在这台计算机上的 24 小时内跳过该通知的文本。

## 在网关后停止批准提示

当服务器端检查无法到达您的会话，并且 API 已停止接受 Claude Code 的回退分类器请求时，自动模式本应检查的大多数操作都需要您批准，否则会被拒绝。在终端中，您会看到 `Auto mode can't check actions in this session, so this one needs your approval`。在 v2.1.337 或更高版本中，VS Code 面板和 Desktop 的 Code 标签页也会进行询问。

在 v2.1.337 或更高版本中，Claude Code 在 `-p` 运行、后台会话、[agent teammates 的分割窗格](https://code.claude.com/docs/zh-CN/agent-teams.md#choose-a-display-mode)、Desktop Routine 以及默认情况下的 Agent SDK 中会直接拒绝操作，而不是询问。如果 `autoMode.soft_deny` 或 `autoMode.hard_deny` 规则来自托管设置或 `--settings` 标志，它也会直接拒绝而不是询问。

在 v2.1.337 或更高版本中，请按照以下步骤停止这些提示或拒绝：

1. 让您的网关放行服务器的检查，如[使会话符合条件](#make-the-session-eligible)中所述。
2. 如果您设置了 `CLAUDE_CODE_AUTO_MODE_SERVER=0`，请将其移除；如果您的网关不需要 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`，也请将其移除。这两个变量中的任何一个都可能关闭服务器的检查，而 `0` 并不能停止这些提示或拒绝。
3. 重新启动 Claude Code。仅执行 `/clear` 是不够的。

在分类器收费通知处按 **Enter** 并不能停止这些提示。如果 Claude Code 提议将您切换到接受编辑模式，请注意该模式没有安全检查。

## 使会话符合条件

如果网关导致自动模式的服务器端检查无法到达您的会话，而您并不负责运行该网关，请将以下要求发送给您公司的管理员或网关提供商。在[上游接受网关所收到的格式](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#format-mismatch-with-the-upstream)的情况下，Claude Code 要求网关原封不动地传递请求和响应，如[网关兼容性指南](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#feature-pass-through)所述：

* **请求**：为了让检查通过，网关需原封不动地转发 `anthropic-beta` 请求头和 `safeguards` 正文字段，因为[两者是成对传递的](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#beta-header-and-body-field-pairs)。在 [Amazon Bedrock InvokeModel 格式](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#api-formats)上，网关转发 `anthropic_beta` 正文字段来代替该请求头。
* **响应**：网关返回响应和流式事件时，不得删除字段或重写工具使用 ID。为了让检查结果通过，网关需保留 `safeguard_results` 字段。

一旦您的网关做到这一点，如果您设置了 [`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/zh-CN/env-vars)，请将其移除。之后新会话将重新使用服务器的检查。`CLAUDE_CODE_AUTO_MODE_SERVER` 是一个临时设置，可能会在后续版本中移除。

在未设置 `CLAUDE_CODE_AUTO_MODE_SERVER` 的情况下设置 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 会关闭服务器的检查，[禁用预发布功能](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#disable-pre-release-capabilities)中所述的情况除外。

## 为什么会出现通知

使用 Pro、Max、Ultra 或 Team 计划时，永远不会看到该通知。要了解哪些会话会向服务器请求分类器检查，请参阅[服务器端分类器审查](https://code.claude.com/docs/zh-CN/permission-modes.md#server-side-classifier-review)。如果您看到该通知，请检查以下常见原因：

* **路径中存在 LLM 网关或代理**：一个会剥离或重写请求头、丢弃它不识别的请求字段或编辑响应的网关。服务器随后永远不会收到检查请求，或 Claude Code 永远不会收到结果。当您的配置或响应识别网关时，通知会将其命名。
* **服务器端检查尚未到达您的平台、区域或凭证**：平台或区域是否执行检查取决于该平台的推出情况。如果您看到通知且路径中没有网关或代理，并且它持续出现，这是可能的原因。要确认，请联系支持或您公司的管理员，或使用 `/feedback` 报告。

要检查处于自动模式的会话，请在 Claude Code 提示符处运行 `/status`：其**自动模式服务器**行在服务器的检查决定会话的操作时读取 `Enabled`，在会话回退后读取 `Disabled`。

当网关截断响应或将结果重写为 Claude Code 无法读取的形式时，您会收到没有判决的拒绝，而不是此通知；请参阅[服务器端分类器审查](https://code.claude.com/docs/zh-CN/permission-modes.md#server-side-classifier-review)。

## 相关资源

* [Auto mode](https://code.claude.com/docs/zh-CN/permission-modes.md#eliminate-prompts-with-auto-mode)：什么是 auto mode 以及它默认阻止的内容
* [服务器端分类器审查](https://code.claude.com/docs/zh-CN/permission-modes.md#server-side-classifier-review)：哪些会话要求服务器检查操作，以及每个会话所需的 Claude Code 版本
* [Gateway compatibility guide](https://code.claude.com/docs/zh-CN/llm-gateway-protocol.md#feature-pass-through)：当网关删除请求头或正文字段时会出现什么问题
* [The server returned no safety verdict](https://code.claude.com/docs/zh-CN/errors.md#the-server-returned-no-safety-verdict)：当服务器对操作没有给出判决时您看到的拒绝
* [有效管理成本](https://code.claude.com/docs/zh-CN/costs.md)：跟踪令牌使用情况并降低 Claude Code 成本
