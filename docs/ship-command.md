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

# 使用 /ship 和 /steward 让 Pull Request 做好合并准备

> 运行 `/ship` 来创建 Pull Request、获取审查，并让 Claude 处理反馈和失败的检查；或运行 `/steward`，对已打开的 Pull Request 跳过审查。

`/ship` 是一个 Claude Code 命令，如果您的分支还没有 Pull Request，它会为您的更改创建一个 Pull Request。Claude 会审查您的更改，并处理反馈和失败的检查，帮助其做好合并准备。

`/ship` 适用于 GitHub、GitLab、Bitbucket 和 Azure DevOps。GitLab 将 Pull Request 称为合并请求（merge request）。首先，请在公共托管平台或[您公司自己的服务器](#connect-a-self-hosted-server)上[设置 `/ship`](#set-up-%2Fship-and-%2Fsteward)。

输入 `/ship` 后，您的更改会经过以下步骤：

![输入 /ship 后所发生过程的示意图。在您的会话中，Claude Code 创建一个 Pull Request，并使用 /code-review 对其进行审查。随后开始监视：Claude 向您的分支推送修复，并响应检查、评论和冲突。当 Pull Request 准备就绪时，由您进行合并。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/ship-flow.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=821ce37cf6a0fe5206f2e6714c6a866c)

1. **Pull Request**：`/ship` 可以以您的身份[提交您的工作、推送您的分支并创建 Pull Request](#what-%2Fship-commits-and-pushes)
2. **审查**：Claude 使用 [`/code-review`](https://code.claude.com/docs/zh-CN/code-review-local) 审查您的更改
3. **监视**：Claude 会在您的 Claude Code 会话中持续检查该 Pull Request。它会处理失败的检查、合并冲突、审查者的评论以及自身审查的发现，并推送修复。这项持续进行的工作称为监视（watch）
4. **合并**：Pull Request 准备就绪后，由您自己进行合并

## 何时使用 /ship 和 /steward

当您的更改已完成时使用 `/ship`；如果要在已打开的 Pull Request 上跳过审查，请使用 [`/steward`](#start-a-watch-with-%2Fsteward)。两个命令都在您的会话中运行，因此其工作会计入您的套餐用量或 API 计费。

Claude Code 还有其他用于审查和修复的功能：

| 您需要 | 使用 |
| :- | :- |
| 仅进行审查 | [`/code-review`](https://code.claude.com/docs/zh-CN/code-review-local) |
| 在反馈到达时从云端会话进行修复 | [Auto-fix](https://code.claude.com/docs/zh-CN/claude-code-on-the-web.md#auto-fix-pull-requests) 或 `/autofix-pr` |
| 面向整个仓库、费用计入组织的 Agent | [Claude Ship](https://code.claude.com/docs/zh-CN/claude-ship.md) |

## 设置 /ship 和 /steward

这两个命令都在您的本地克隆中运行。请先检查以下要求：

* **Claude Code**：对于 GitHub，请使用 v2.1.333 或更高版本；对于其他托管平台，请使用 v2.1.348 或更高版本。如果缺少 `/ship`，请参阅 [/ship 在您的会话中不可用](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#%2Fship-isn’t-available-in-your-session)
* **git**：2.38 或更高版本。在原生 Windows 上，[监视](#what-claude-does-during-a-watch)需要 [Git for Windows](https://code.claude.com/docs/zh-CN/setup.md#install-on-native-windows) 和 Claude Code v2.1.339 或更高版本
* **权限模式**：如果希望 Claude 在无人值守的情况下工作，请选择[自动模式](https://code.claude.com/docs/zh-CN/permission-modes.md#eliminate-prompts-with-auto-mode)。在[手动模式和 `acceptEdits` 模式](https://code.claude.com/docs/zh-CN/permission-modes#available-modes)下，Claude 会在每个权限提示处等待。在计划模式、`bypassPermissions` 模式或[后台会话](https://code.claude.com/docs/zh-CN/agent-view.md)中，不会开始任何监视

> [!WARNING]
>
> 仅当您信任所有能够合并到基础分支或推送到您分支的人时，才运行监视。他们中的任何人都可以使用您的凭据在您的计算机上运行程序。

### 准备好您的更改

`/ship` 可能会提交您所有未提交的更改（包括新文件），并推送您尚未推送的提交。在输入该命令之前，请执行以下步骤：

1. 在 shell 中运行 `git status`，然后对每个不希望放入 Pull Request 的文件运行 `git stash push -u -- <file>`。监视结束后，`git stash pop` 会将它们恢复。将尚未准备好的提交移到另一个分支。
2. 检查文件内容中是否含有机密信息，因为 `/ship` 只检查文件名（例如 `.env`）。诸如 `Read(./notes.txt)` 之类的拒绝规则并不能将文件排除在提交之外。
3. 在公开仓库中，请在默认分支以外的分支上自行提交更改，因为 `/ship` 不会在公开仓库中提交。
4. 在具有多个远程仓库的 GitLab、Bitbucket 或 Azure DevOps 克隆中，请[自行推送新分支](#open-a-pull-request-yourself)。

### 登录您的代码托管平台

要让 `/ship` 打开 Pull Request，请在您的托管平台上登录一次：

> [tab] GitHub
>
> 安装 [GitHub CLI](https://cli.github.com) 2.63 或更高版本，并在 shell 中运行 `gh auth login`。对于 GitHub Enterprise，请添加 `--hostname <host>`。

> [tab] gitlab.com、bitbucket.org 或 Azure DevOps
>
> 使用 Claude API 密钥、Amazon Bedrock 等云提供商、Claude apps gateway 或 HIPAA 就绪组织时，`/ship` [不会为您推送](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-session-has-a-limited-watch)。
>
> 否则，HTTPS 和 SSH 远程仓库都需要已保存的登录信息，通常是令牌：
>
> 1. 输入 `/ship`。如果 git 已有您的托管平台接受的登录信息，`/ship` 现在就可以[提交、推送并打开 Pull Request](#run-%2Fship-on-a-finished-change)。
> 2. 如果 `/ship` 打印了创建和保存令牌的步骤，请在另一个终端中按步骤操作。在 GitLab 上，请创建具有 `api` 作用域的个人访问令牌。等待 Claude 的审查完成，然后再次输入相同的命令。
>
> 如果您看到的是 **Sign in to Bitbucket** 或 **Sign in to gitlab.com** 之类的对话框，请创建其中描述的令牌并将其粘贴到该对话框中。
>
> 在 bitbucket.org 和 Azure DevOps 上，Claude 可能会跳过队友的评论。在私有仓库中，您可以[允许这些评论](#add-a-reviewer-or-a-review-bot)。

### 连接自托管服务器

您可以连接公司自己的 GitLab 或 Bitbucket Data Center 服务器。这不适用于[Claude API 密钥、云提供商、Claude apps gateway 或 HIPAA 就绪组织](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-session-has-a-limited-watch)。对于 GitHub Enterprise，请[使用 `gh` 登录](#sign-in-to-your-code-host)。

> [!WARNING]
>
> 仅连接您信任的服务器。Claude Code 会将 git 为该服务器保存的密码或令牌，或者您粘贴到登录对话框中的令牌，发送到该服务器的 Web API。要阻止这种行为，请在 `~/.claude.json` 中将 `codeHostReads` 下的 `yes` 改为 `no`。

要连接您的服务器，请在 Claude Code CLI 中执行以下步骤：

1. [准备好您的更改](#get-your-change-ready)，因为 `/ship` 会继续执行提交和推送。
2. 输入 `/ship` 并附上仓库页面的地址，例如 `/ship https://git.example.com/team/app`。
3. 当 Claude Code 询问您的服务器时（现在或在下一步之后），选择 **Yes**。预选的答案会跳过 `/ship` 自身的提交和推送。
4. 如果对话框要求提供令牌，请创建一个令牌并将其粘贴到该对话框中。如果 `/ship` 打印了创建和保存令牌的步骤，请在另一个终端中按步骤操作，然后在 Claude 的审查完成后再次输入相同的 `/ship` 命令。

在 Azure DevOps Server、Gitea 或位于子路径下的 GitLab 上，请[自行打开 Pull Request](#open-a-pull-request-yourself)。在这些平台上，监视可以解决冲突并推送，但无法看到检查或评论。

### 各代码托管平台的差异

下表显示了各托管平台的不同之处：

| 主题 | GitHub | GitLab、Bitbucket 和 Azure DevOps |
| :- | :- | :- |
| 谁可以获得提交、推送和回复 | 所有拥有 `/ship` 的人 | 使用 Claude API 密钥或在 [HIPAA 就绪组织](https://code.claude.com/docs/zh-CN/hipaa-setup.md)中不可用。尚不支持通过 [Claude apps gateway](https://code.claude.com/docs/zh-CN/claude-apps-gateway) 或 Amazon Bedrock 等[云提供商](https://code.claude.com/docs/zh-CN/third-party-integrations.md)使用。这些会话可以获得审查和[受限的监视](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-session-has-a-limited-watch) |
| 除您之外，Claude 会处理哪些人的评论 | 拥有写入权限的人，以及 github.com 上 Claude 的机器人 | GitLab：具有 Developer 或更高角色的人。Bitbucket：默认审查者，以及在 Data Center 上能够推送的人。Azure DevOps：分支策略中单独指定为必需审查者的人 |
| 失败的检查 | Claude 读取 GitHub Actions 日志并重新运行失败的作业 | Claude 仅读取来自 GitLab CI/CD、Bitbucket Pipelines 和 Azure Pipelines 的日志。它可以重新运行部分 GitLab 作业和 Azure 构建 |
| 来自 fork 的 Pull Request | 添加[指向父仓库的远程仓库](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#github-enterprise-and-forks)。如果您无法推送到那里，监视只会运行到其他人发表评论或审查为止 | Claude 无法看到其检查或评论。请指定基础分支，例如 `/ship upstream/main` |
| 其他基础分支 | 自行打开 Pull Request | 每次都需指定，例如 `/ship origin/develop` |
| 针对 `git push` 的 ask 规则，或针对 shell 命令的托管 hook | 在终端中，`/ship` 仍会提交和推送 | 在终端中，`/ship` 会将提交和推送留给您处理 |
| 启用[沙箱](https://code.claude.com/docs/zh-CN/sandboxing.md)时 | 在终端中，请使用 HTTPS 远程仓库 | 在终端中，请使用自动模式和 HTTPS 远程仓库。管理员的[锁定域名列表](https://code.claude.com/docs/zh-CN/settings-reference.md#sandbox-network-allowmanageddomainsonly)可能会阻止推送 |

## 运行 /ship 或 /steward

在终端中，于您的克隆中打开 Claude Code，然后在输入框中输入 `/ship` 或 `/steward`。

### 对已完成的更改运行 /ship

如果您是在 Claude 的协助下完成更改的，请使用同一个会话，因为 Claude 会根据会话中的对话撰写提交信息。任何能看到该 Pull Request 的人都可以阅读这条信息。

> [!NOTE]
>
> 按下 Enter 后，`/ship` 可以以您的身份[提交您的工作、推送您的分支并创建 Pull Request](#what-%2Fship-commits-and-pushes)。在提交之前以及推送之前，都会显示一行以 `(esc to cancel)` 结尾的文字，说明即将执行的操作。如需取消，请在几秒钟内、`/ship` 自动继续之前按下 `Esc`。

如果您在推送之前取消，`/ship` 所做的提交会保留。要撤销该提交并保留您的文件，请在 shell 中运行 `git reset HEAD~1`。

### /ship 提交和推送的内容

在审查之前，`/ship` 可以提交您的更改、推送分支并创建 Pull Request。如果位于默认分支上，它会创建一个新分支，并将您的检出切换到该分支。

在以下情况下，`/ship` 会采取不同的处理方式：

* **该分支已有他人打开的 Pull Request**：`/ship` 本身不会提交或推送您的工作
* **某个未提交文件的名称暗示其包含机密信息，例如 `.env`**：在非公开仓库中，`/ship` 本身不会提交或推送任何内容
* **该分支已有您自己打开的 Pull Request**：`/ship` 可以提交并推送到该 Pull Request。[在某些情况下](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-pull-request-is-already-open)，它不会提交您的更改。在 bitbucket.org 上，请先关闭自动合并，因为该推送可能会在审查之前就被合并
* **仓库是公开的**：`/ship` 不会提交您的更改。在终端中，它会推送默认分支以外的分支上的提交，并在尚无已打开的 Pull Request 时创建一个 Pull Request

如果随后开始监视，您尚未推送的提交[可以随 Claude 的下一次推送一起推送](#keep-working-while-a-watch-runs)。对于其他情况，请参阅 [/ship 未提交或推送任何内容](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)。

### 自行创建 Pull Request

如需草稿、fork 或您仓库的 Pull Request 模板，或者在 `/ship` 不会为您推送的情况下，请按以下步骤操作：

1. 在默认分支以外的分支上提交您的工作，然后在 shell 中运行 `git push -u origin <branch>`。
2. 在您的托管平台上创建 Pull Request。
3. 在 Claude Code 输入框中键入 `/ship`；如果 Claude 已审查过该更改，则键入 `/steward`。

### 使用 /steward 开始监视

要跳过审查并启动监视，请检出您自己已打开的 Pull Request 的分支，然后在 Claude Code 输入框中键入 `/steward`。在让监视无人值守之前，请参阅[决定在何处运行监视](#decide-where-to-run-a-watch)。

`/steward` 与 [PR Steward](https://code.claude.com/docs/zh-CN/pr-steward.md)（由组织设置的 Agent）是不同的。如果您的 Pull Request 带有 PR Steward 标签，请在开始监视之前[从 PR Steward 接管](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-pull-request-or-branch-isn’t-ready-for-a-watch)。

### 在 VS Code 或 Desktop 应用中运行 /ship

在 [VS Code 扩展](https://code.claude.com/docs/zh-CN/vs-code.md)和 Desktop 应用的 [Code 标签页](https://code.claude.com/docs/zh-CN/desktop.md)中，`/ship` 可能会显示一张卡片，在提交和推送之前等待您的回答：

* **Allow**：`/ship` [提交、推送并创建 Pull Request](#what-%2Fship-commits-and-pushes)，然后 Claude 审查您的更改
* **Deny**：`/ship` 结束且不进行审查。已在运行的监视会继续
* **Allow, and don't ask again**：VS Code 可能会显示此选项。`/ship` 会像选择 **Allow** 时一样继续，并在您的[用户设置](https://code.claude.com/docs/zh-CN/settings.md#settings-files-and-who-they-affect)中为该仓库保存一条 `Ship` 允许规则。需要 Claude Code v2.1.347 或更高版本

如需再次被询问，请在 [`/permissions`](https://code.claude.com/docs/zh-CN/permissions#manage-permissions) 中删除 `Ship` 规则。

在 VS Code 和 Desktop 应用中，`/ship` [在某些情况下](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)会跳过该卡片以及它自身的提交和推送，例如仓库是公开的或已开启沙箱隔离时。

## 监视期间 Claude 会做什么

监视是 Claude 对您的 Pull Request 持续进行的工作，它在 `/ship` 的审查之后或您输入 `/steward` 时开始。Claude 使用您的登录身份，因此它的工作会显示在您的名下。

在自动模式下，Claude 可以在不询问的情况下执行以下操作：

* 处理其判定为问题的审查发现
* 发布一条总结其审查的评论
* 向您的分支推送提交
* 将基础分支合并到您的分支中，例如以解决冲突
* 处理失败的检查，并[在大多数托管平台上](#what-differs-by-code-host)重新运行失败的检查
* 回复审查评论、解决讨论串，并在 GitHub 上重新请求审查

当检查通过且评论都已回复时，Claude 可以在会话中告知您。请您自己合并 Pull Request。能否合并取决于您的权限和仓库的分支规则。

### 添加审查者或审查机器人

Claude 会处理来自您以及[默认来自部分审查者](#what-differs-by-code-host)的评论。您可以添加其他您[信任](#whose-comments-to-trust)的人员：

* **审查机器人**：输入 `/steward +` 加上机器人的[名称](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#claude-skips-a-review-bot’s-comments)，例如 `/steward +my-lint-bot`
* **私有 bitbucket.org 或 Azure DevOps 仓库中的审查者**：在您允许之前，Claude 可能会跳过他们的评论。请将他们添加为审查者。在他们发表评论后，输入 `/steward` 并对 `Let Claude act on this reviewer's comments` 回答 yes。您可以在 `~/.claude.json` 中的 `codeHostReviewers` 下更改您的回答

### 在监视运行时继续工作

监视运行期间，请保持会话打开，保持计算机处于唤醒状态，并保持 Pull Request 的分支处于检出状态。Claude 与您在同一个检出中编辑文件。

* **要开始下一个更改**：请在另一个文件夹（例如仓库的第二个克隆）中工作，并在那里打开另一个 Claude Code 会话
* **要推送您自己的提交**：请指定远程和分支，例如 `git push origin <branch>`。如果您更改 git 的设置，例如使用 `git push -u` 或 `git branch -u`，监视会结束
* **您尚未推送的提交**：它们可能会随 Claude 的下一次推送一起推送上去
* **您未提交的工作**：Claude 可能会编辑您正在处理的文件，并可能提交它。当 Claude 在没有您消息的情况下行动时，Claude Code 会拒绝 Claude 执行以下命令：`git stash`、`git reset`、`git checkout`、`git add -A` 和 `git commit -a`

### 让 Claude 先与您确认

要在 Claude 处理 `/ship` 的审查发现或审查者的评论之前先查看它们，请在审查运行期间发送类似下面的消息：

```text theme={null}
From now on, don't push code changes or reply to reviewers without asking me first. Show me the review findings and wait.
```

该消息是对 Claude 的请求，Claude Code 不会强制执行它。

### 为仓库中的监视保存指令

要告诉 Claude 哪些检查重要以及如何运行测试，请在仓库顶层文件夹中的 `.claude/skills/steward/SKILL.md` 保存指令。[PR Steward 读取同一个文件](https://code.claude.com/docs/zh-CN/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository)，该章节中有一个示例。

Claude 可能会跳过安装或下载内容的行，并且[Claude Code 在监视期间阻止的内容](#what-claude-code-blocks-during-a-watch)保持不变。如果您在监视运行时自行添加或编辑该文件，监视会结束。

## 检查、停止或重新启动监视

[监视](#what-claude-does-during-a-watch)在您的会话中运行，因此您可以在 Claude Code 输入框中检查和停止它。

### 检查监视是否正在运行

在终端中，于 Claude Code 输入框中输入 `/tasks`。审查完成后，当 Claude 处于空闲状态时，正在运行的监视会以定时任务的形式出现在列表中，其名称以 `/steward --tend` 开头。

### 哪些情况会结束监视

监视结束后，请查找以 `Stopped watching` 开头的行。[监视已停止](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#a-watch-stopped)列出了它给出的原因。

监视会在以下等情况下结束：

| 位置 | 结束监视的情况 |
| :- | :- |
| Pull Request 上 | 它被合并或关闭、[PR Steward](https://code.claude.com/docs/zh-CN/pr-steward.md) 为其添加了标签，或已过去七天。无法查看检查或评论的监视在您将其关闭后可能会继续进行 |
| 键盘操作 | 在终端中，您在输入框中或在 Claude 工作时按下 `Esc` 或 `Ctrl+C`。按一次即可结束监视，且没有确认。在 Desktop 应用中停止 Claude 也可能结束监视 |
| 您的检出中 | 您检出了另一个分支，或更改了 git 的设置 |
| 会话中 | 会话结束、您开始另一个监视或带任务的 `/loop`、您运行了 `/clear`、`/resume` 或 `/branch`，或者在 Claude 下次检查 Pull Request 时会话处于计划模式 |
| 失败之后 | 错误、被拒绝的权限提示或用量限制可能导致其提前结束 |

### 停止或重新启动监视

要结束监视，请在运行该监视的会话中，于 Claude Code 输入框中输入 `/ship stop`。如果输入时 Claude 正在工作，监视会在当前轮次结束时结束，因此 Claude 在该轮次中推送或发布的内容仍会到达 Pull Request。要同时停止该轮次，请按 `Esc`。

要重新开始监视，请输入 [`/steward`](#start-a-watch-with-%2Fsteward)，并加上您指定过的任何基准分支或机器人。

## 决定在哪里运行监视

在[监视](#what-claude-does-during-a-watch)期间，Claude 使用您的登录身份工作。

### 监视期间 Claude Code 阻止的内容

当 Claude 在没有您消息的情况下行动时，Claude Code 会阻止 Claude 直接执行用于合并 Pull Request、批准 Pull Request、启用自动合并或强制推送的 `gh` 和 `git` 命令。

此时，Claude Code 还会将 Claude 的 `gh` 和 `git` 命令限制在一个简短的列表中，并拒绝监视不需要的工具，例如连接器、`WebFetch` 和 `WebSearch`。要查看这些限制，请在监视运行期间输入 `/ship terms`。

> [!WARNING]
>
> 监视使用您的 `gh` 和 `git` 登录身份，因此如果您仓库的分支规则允许您在无需他人审批的情况下合并 Pull Request，它仍可能合并该 Pull Request。请参阅[监视何时可能导致合并](#when-a-watch-can-lead-to-a-merge)。会话中的某项设置（例如权限规则或 hook）可能会[让命令绕过这些限制](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#messages-during-a-watch)。

### 监视在您的计算机上运行的代码

在监视期间，来自以下每个来源的代码都可能使用您的凭据在您的计算机上运行：

| 来源 | 会发生什么 |
| :- | :- |
| 基础分支 | Claude 可能会将基础分支合并到您的分支中，包括会自行运行的脚本 |
| 其他人推送到您分支的内容 | Claude 被指示将其合并进来 |
| 来自您分支的程序，例如您的测试 | Claude 会运行它们。它们可以使用您的凭据进行合并或强制推送。Claude Code 只会在会话的权限模式下检查启动它们的命令 |
| 您的 Claude Code hook | 它们会在不询问的情况下运行，并可能运行 Claude 编辑过的文件 |
| [`.claude/skills/steward/SKILL.md`](https://code.claude.com/docs/zh-CN/pr-steward-pull-requests#save-pr-steward-instructions-for-everyone-in-a-repository) | 如果您的检出中有该文件，Claude 会遵循它。任何能够合并到该仓库的人都可以写入该文件 |

如果 Claude Code 发现合并基础分支或其他人推送的内容会更改其设置、`.mcp.json` 或 git 的配置文件，Claude 会将该合并留给您处理。

### 信任哪些人的评论

评论可能导致 Claude 运行命令并推送，因此请只添加您信任的审查者和机器人。按作者筛选并不是安全边界。在 Bitbucket 和 Azure DevOps 上，即使默认审查者和必需审查者没有推送权限，Claude 也可能根据他们的评论采取行动。

### 监视何时可能导致合并

以下等情况可能导致合并：

| 情况 | 会发生什么 |
| :- | :- |
| Pull Request 已启用自动合并或自动完成 | 一旦检查和审查允许，托管平台就会合并。Claude 在监视期间的操作（例如解决某个讨论串）可能促成这一点。要防止这种情况，请关闭自动合并或自动完成 |
| 在终端会话中，您在 Claude 空闲时输入消息 | 在 Claude 回复您的消息期间，[Claude Code 的限制](#what-claude-code-blocks-during-a-watch)处于关闭状态。Claude 处理在此期间到达的后台任务结果时，这些限制也处于关闭状态。在自动模式下，Claude 随后可能被允许进行合并 |

### 适用于 /ship 和 /steward 的权限规则和 hook

Claude Code 会自行在[沙箱之外](https://code.claude.com/docs/zh-CN/sandbox-reference.md#what-runs-outside-the-sandbox)运行 `/ship` 自身的提交、推送和 Pull Request 命令。在监视期间，当 Claude 在没有您消息的情况下行动时，它会以 `git -c core.hooksPath=/dev/null push` 的形式编写其 git fetch、合并、提交和推送命令。在原生 Windows 上，其形式为 `git -c core.hooksPath=//./NUL push`。

下表显示规则和 hook 如何生效：

| 设置 | 对于 `/ship` 自身的提交和推送 | 监视期间 |
| :- | :- | :- |
| 诸如 `Bash(git push *)` 的[拒绝规则](https://code.claude.com/docs/zh-CN/permissions.md#manage-permissions) | `/ship` 将这些步骤留给您处理 | 不会开始监视 |
| 对 `Bash(git push *)` 或 `Bash(git *)` 进行询问的规则 | `/ship` 在没有该提示的情况下[仍可以提交和推送](#what-differs-by-code-host) | 该规则适用，包括在自动模式下。当该规则提示您时，监视会等待您的回答 |
| 自动模式的检查，以及诸如 `PreToolUse` 的工具 hook | 它们不会运行。在 VS Code 和桌面应用中，如果您的组织或该仓库针对 shell 命令设置了 `PreToolUse` 或 `PermissionRequest` hook，`/ship` 可能会跳过提交和推送 | 它们不适用于 Claude Code 在沙箱之外自行运行的 `gh` 和 `git` 命令，例如读取 Pull Request 的命令 |
| 仓库 hooks 文件夹中的 Git 钩子 | 它们会运行 | 在这些轮次中，它们不会针对 Claude 的 fetch、合并、提交和推送运行 |

### 您的 GitLab、Bitbucket 或 Azure DevOps 令牌会发送到哪里

在 GitLab、Bitbucket 和 Azure DevOps 上，Claude Code 通过托管平台的 Web API 进行读写。它可能会将 git 为该仓库 HTTPS 地址保存的令牌或密码发送给该 API。使用 SSH 远程仓库并不能阻止这一点，[受限监视](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting.md#your-session-has-a-limited-watch)中除外。

Claude Code 按以下方式处理该登录凭据：

* **发送到哪里**：gitlab.com、api.bitbucket.org、dev.azure.com 或您的自托管服务器。仅对于自托管服务器，会先询问您
* **git 的登录凭据保存在哪里**：保存在您的 git [凭据助手](https://git-scm.com/docs/gitcredentials)中。`store` 助手会以未加密的形式将其保存在磁盘上
* **粘贴的令牌保存在哪里**：您粘贴到登录对话框中的令牌会保存在 macOS 钥匙串中，或[与您的 Claude 登录信息一起](https://code.claude.com/docs/zh-CN/authentication.md#credential-management)保存
* **停止 Web API 调用**：将托管平台的主机名（不带端口）添加到 [`sandbox.network.deniedDomains`](https://code.claude.com/docs/zh-CN/settings-reference#sandbox-network-denieddomains)。这也会停止 `/ship` 的提交和推送。仍可能出现 Claude Code `about to read` 该 API 的通知，但不会实际进行调用。Claude Code 自行运行的 Git 命令仍会连接该托管平台

## 为您的组织关闭 /ship 和 /steward

要关闭这两个命令，请在[托管设置](https://code.claude.com/docs/zh-CN/managed-settings.md)中的 [`skillOverrides`](https://code.claude.com/docs/zh-CN/skills#override-skill-visibility-from-settings) 下设置这些键。`ship-local` 是 `/ship` 背后的 skill。

以下示例同时关闭两者：

```json theme={null}
{
  "skillOverrides": {
    "ship-local": "off",
    "steward": "off"
  }
}
```

您也可以将 [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/zh-CN/env-vars#variables) 设置为 `1`，例如在托管设置的 `env` 下设置。

要阻止 `/ship` 自身的推送，请在托管设置中添加诸如 `Bash(git push *)` 的[拒绝规则](https://code.claude.com/docs/zh-CN/permissions.md#manage-permissions)。有了该规则，不会开始任何监视。

## /ship 和 /steward 的参数

要组合多个参数，请将 effort 级别放在最前面，例如 `/ship low +my-lint-bot`。

| 您输入 | 命令 | 作用 |
| :- | :- | :- |
| `low`、`medium`、`high`、`xhigh` 或 `max` | `/ship` | 以该 effort 级别请求审查。默认值为 `high` |
| `41`，或 Pull Request 的 URL | `/ship`、`/steward` | 在 GitHub 上，处理该 Pull Request。对于监视，它必须是您自己的，并且其分支已检出 |
| `+botname` | `/ship`、`/steward` | 同时读取[该机器人的评论](#add-a-reviewer-or-a-review-bot) |
| `origin/develop`，或其他远程及分支 | `/ship`、`/steward` | 在 GitLab、Bitbucket 和 Azure DevOps 上，指定基础分支。请在默认分支以外的分支上输入 |
| 您的仓库的网址 | `/ship`、`/steward` | [连接自托管的 GitLab 或 Bitbucket 服务器](#connect-a-self-hosted-server) |
| `stop` | `/ship`、`/steward` | 结束监视 |
| `terms` | `/ship`、`/steward` | 显示 Claude 在监视期间可以做什么以及受到哪些限制。在监视运行期间输入，可查看您的托管平台的条款 |

## 相关资源

* [排查 `/ship` 和 `/steward` 的问题](https://code.claude.com/docs/zh-CN/ship-command-troubleshooting)：这些命令输出的消息及应对方法
