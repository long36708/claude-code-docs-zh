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

# 排除 /ship 和 /steward 的故障

> 查找 `/ship` 或 `/steward` 的消息或症状：命令缺失、未提交或推送任何内容、监视未启动，或监视已停止。

[`/ship`](https://code.claude.com/docs/zh-CN/ship-command) 是一个 Claude Code 命令，用于在 GitHub、GitLab、Bitbucket 或 Azure DevOps 上创建 Pull Request 或合并请求。Claude 会审查您的更改，然后在您的会话中继续处理该 Pull Request。这项持续进行的工作称为监视（watch）。`/steward` 用于对已经打开的 Pull Request 启动监视。

要查找 Claude Code 打印的消息，请在此页面中搜索其中的文字。

下表列出了 `/ship` 和 `/steward` 的问题以及涵盖每个问题的章节：

| 发生的情况 | 前往 |
| :- | :- |
| `/ship` 不在 `/` 菜单中，或 Claude Code 无法识别它 | [您的会话中没有 /ship](#%2Fship-isn’t-available-in-your-session) |
| 您输入了命令，它打印了一条消息但没有启动 | [/ship 或 /steward 打印了一条消息且未启动](#%2Fship-or-%2Fsteward-printed-a-message-and-didn’t-start) |
| 命令已运行，但没有提交或推送任何内容 | [/ship 未提交或推送任何内容](#%2Fship-committed-or-pushed-nothing) |
| 在贵公司自己的 GitLab 或 Bitbucket 服务器上，`/ship` 没有打开任何内容，或 Claude 看不到检查或评论 | [Claude Code 无法使用自托管服务器的 Web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api) |
| 您的仓库位于 GitLab、Bitbucket 或 Azure DevOps 上 | [在 GitLab、Bitbucket 或 Azure DevOps 上使用 /ship](#%2Fship-on-gitlab-bitbucket-or-azure-devops) |
| Pull Request 已打开，但 Claude 没有跟进它 | [未启动监视](#no-watch-started) |
| Claude 曾在跟进，但停止了 | [监视已停止](#a-watch-stopped) |
| Claude 跟进期间出现了一条消息 | [监视期间的消息](#messages-during-a-watch) |
| Pull Request 与您的预期不符 | [意料之外的 Pull Request 结果](#pull-request-results-that-you-didn’t-expect) |
| 自定义的 `/ship` 或 `/steward` 命令停止工作 | [自定义的 /ship 或 /steward 命令停止加载](#a-custom-%2Fship-or-%2Fsteward-command-stopped-loading) |

## /ship 或 /steward 缺失或未启动

当命令不存在，或者命令输出了一条消息时，请从这里开始。

### 您的会话中没有 /ship

`/ship` 不在 `/` 菜单中、输入它会启动 `/code-review`，或者您看到 `Unknown command: /ship`。如果您在云端会话中，请改为在本地克隆中通过 Claude Code CLI 运行 `/ship`。

在您自己的计算机上，请执行以下步骤：

1. 在 shell 中运行 `claude update`，然后退出并重新启动 `claude`。在 VS Code 或 Desktop 应用中，请改为更新扩展或[应用](https://code.claude.com/docs/zh-CN/desktop.md#claude-code-version-in-the-code-tab)，然后启动新会话。
2. 如果 `/ship` 仍然缺失，请再次退出并启动 `claude`，因为新功能[可能需要第二次启动](https://code.claude.com/docs/zh-CN/env-vars.md#first-session-after-an-install-or-upgrade)才会显示。
3. 在 Desktop 应用之外，在 Claude Code 提示符下运行 `/status`。其中的 `Setting sources` 行列出了已加载的设置。在您自己的每个[设置文件](https://code.claude.com/docs/zh-CN/settings.md#find-or-create-your-settings-files)中，删除 [`disableBundledSkills`](https://code.claude.com/docs/zh-CN/settings-reference#disablebundledskills) 以及 [`skillOverrides`](https://code.claude.com/docs/zh-CN/skills#override-skill-visibility-from-settings) 下的任何 `ship-local` 条目。如需更改托管设置，请联系您的管理员。
4. 检查您的会话是否[跳过了功能标志获取](https://code.claude.com/docs/zh-CN/env-vars.md#features-that-need-feature-flag-fetching)。在第三方提供商上或在 Claude apps 网关会话中，`/ship` 需要 Claude Code v2.1.331 或更高版本。在任何其他会话中，请取消设置任何会关闭获取的变量，例如 `DISABLE_TELEMETRY`。在使用第三方提供商的 Desktop 应用中，`/ship` 和 `/steward` 可能处于关闭状态，因此请从 CLI 运行它们。
5. 检查是否在 shell 中或设置文件的 `env` 下设置了 [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/zh-CN/env-vars#variables)。取消设置它，然后退出并重新启动 `claude`。该变量需要 Claude Code v2.1.331 或更高版本。

### skillOverrides 条目关闭了 /ship 或 /steward

如果您看到 `Skill "ship-local" is disabled via skillOverrides`，或针对 `steward` 的相同消息，请从您的设置中删除该命令的 [`skillOverrides`](https://code.claude.com/docs/zh-CN/skills#override-skill-visibility-from-settings) 条目。要更改托管设置中的条目，请联系您的管理员。

### /ship 或 /steward 打印了一条消息且未启动

下表按开头文字列出了 `/ship` 或 `/steward` 在未启动时打印的消息，以及相应的处理方法：

| 消息 | 处理方法 |
| :- | :- |
| `This session was started by another session` | 在您自己启动的会话中运行它 |
| `Usage: /ship` 或 `Usage: /steward` | 对照[参数](https://code.claude.com/docs/zh-CN/ship-command.md#arguments-for-%2Fship-and-%2Fsteward)检查您输入的内容 |
| `Nothing started. /ship starts only from a line that you type`，或针对 `/steward` 的相同消息 | 在 Claude Code 提示符处亲自输入该命令。它不会通过 `claude -p` 或程序启动 |
| `Nothing started. This line` | 在 Claude Code 提示符下亲自输入该命令 |
| `Nothing started. Claude Code's built-in /ship is turned off while`，或针对 `/steward` 的相同消息 | 取消设置消息中指出的变量（例如 `CLAUDE_CODE_DISABLE_SHIP`），然后重新启动 Claude Code |
| `Nothing started. Claude Code's built-in /ship doesn't start in this kind of session`，或针对 `/steward` 的相同消息 | 您是在 `claude -p` 等位置输入的。请在终端中运行 `claude` 并在其中输入该命令 |
| `Nothing started. /ship is a command built into Claude Code`，或针对 `/steward` 的相同消息 | 另一个命令（例如某个插件的命令）与其同名。要运行内置命令，请再次输入同一行内容。要运行另一个命令，请按照消息操作，消息会给出其名称或说明在哪里可以找到它 |
| `Bundled skills are disabled by your organization's policy` | 请 Owner 启用 [**Plugins and skills**](https://claude.ai/admin-settings/skills?tab=policy) |
| `/ship didn't start:` 或 `/steward didn't start:` | 消息的其余部分会说明需要检查的内容。例如，在计划模式下，请[退出计划模式](https://code.claude.com/docs/zh-CN/permission-modes.md#switch-permission-modes)，然后再次运行该命令 |
| `/ship is turned off right now`，或针对 `/steward` 的相同消息 | 如果消息提示运行 `/login`，请在 Claude Code 提示符处运行它，然后再次运行该命令。否则，一个原因是 `CLAUDE_CODE_DISABLE_SHIP` 是在会话启动后设置的，例如在设置文件的 `env` 下。取消设置它，退出并重新启动 `claude`，然后运行该命令 |
| `/ship can't start from a queued message` 或 `/steward can't start from a queued message` | 等待 Claude 完成，然后再次运行 |

### GitHub CLI 尚未就绪

`/ship` 和 `/steward` 通过 GitHub CLI `gh` 访问 GitHub：

| 消息 | 处理方法 |
| :- | :- |
| `GitHub CLI (gh) isn't installed` 或 `GitHub CLI (gh) isn't signed in` | 安装它，在 shell 中运行 `gh auth login`，然后再次运行该命令 |
| `Claude Code can't find GitHub CLI (gh)`，在[原生 Windows](https://code.claude.com/docs/zh-CN/setup.md#install-on-native-windows) 上 | 如果尚未安装 GitHub CLI，请先安装。退出 Claude Code 以及运行它的终端、编辑器或应用。在新终端中运行 `gh auth login`，然后启动 Claude Code 并再次运行该命令 |
| `gh couldn't tell me about a pull request here` | 括号中的文字说明了失败的内容。要查看 `gh` 自身的错误，请在 shell 中运行 `gh pr view`。一个原因是您检出的仓库的所有远程都不在 `gh` 已登录的 GitHub 主机上。对于 GitHub Enterprise，请在 shell 中运行 `gh auth login --hostname HOST` |
| `I can't watch the branch with git alone` 或 `I can't watch this branch:` | 您检出的仓库中没有任何远程仓库位于 `gh` 已登录的 GitHub 主机上。对于 GitHub Enterprise，请在 shell 中运行 `gh auth login --hostname HOST`，然后再次运行该命令。在其他主机上，该消息或其上方的几行会说明需要修复的内容，例如先推送分支。请参阅[自行打开 Pull Request](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself) 或[自托管服务器的 Web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api) |

## /ship 未提交或推送任何内容

在某些情况下，`/ship` 会将提交或推送留给您自行完成，并说明原因。其消息可能以 `Nothing committed or pushed`、`Nothing pushed`、`I didn't push anything`、`There is no pull request to watch` 或 `This branch has no open pull request` 开头。另请参阅[在 GitLab、Bitbucket 或 Azure DevOps 上使用 /ship](#%2Fship-on-gitlab-bitbucket-or-azure-devops)。

在 VS Code 和 Desktop 应用中，消息可能显示 `didn't commit or push anything`。此时的原因还包括已开启[沙箱隔离](https://code.claude.com/docs/zh-CN/sandboxing.md)以及[某些 hook](https://code.claude.com/docs/zh-CN/ship-command.md#permission-rules-and-hooks-that-apply-to-%2Fship-and-%2Fsteward)。在这些情况下，请在默认分支以外的分支上提交，并自行创建 Pull Request。否则，请找到您对应的情况并执行该行中的步骤。无论哪种情况，之后都请使用相同的参数再次运行 `/ship`。

### 公开仓库以及 /ship 不会提交的文件

`/ship` 在提交之前会检查仓库以及每个已更改文件的名称：

| 情况 | 处理方法 |
| :- | :- |
| `For a public repository /ship doesn't commit anything for you` 或 `from this window /ship doesn't push to a public one` | 请自行在默认分支以外的分支上提交您的工作。如果您在 VS Code 或 Desktop 应用中，请切换到终端会话 |
| 对于 `.env` 或 `password.txt` 等已更改的文件，出现 `By its name, this file may hold secrets` 或 `By their names, these files may hold secrets` | 如果其中不包含机密信息，请在默认分支以外的分支上自行提交您的工作。否则，请将其搁置，例如在 shell 中使用 `git stash push -u -- <file>` |
| 消息中列出了并非由您创建的空文件，例如 `.bashrc` 或 `.gitconfig` | 在 Linux 和 WSL2 上，当沙箱化命令运行时，[沙箱](https://code.claude.com/docs/zh-CN/sandboxing.md)会在您的检出目录中保留空文件。沙箱在命令结束之前都需要这些文件，因此在此之前不要 stash、提交或删除它们。停止该命令（例如通过 [`/tasks`](https://code.claude.com/docs/zh-CN/commands#all-commands)），或等待其结束，沙箱就会移除这些文件。如果在所有沙箱化命令都结束后这些文件仍然存在，请[删除残留文件](https://code.claude.com/docs/zh-CN/errors.md#stale-sandbox-mask-files-left-by-a-killed-session) |
| 对于用于配置 git、CI 或编码 Agent 的文件（例如 `.gitignore`），出现 `Your work changes files that can run code or set rules elsewhere` | 在默认分支以外的分支上自行提交您的工作 |

### /ship 无法提交或推送的分支

`/ship` 需要一个它可以提交和推送的分支：

| 情况 | 处理方法 |
| :- | :- |
| `there is nothing here to open one for`：您没有未提交的更改，并且该分支上的每个提交都已在默认分支上，或者合并这些提交不会给默认分支带来任何改变 | 进行更改，或检出包含您工作的分支 |
| `you're on the default branch, which /ship never pushes` | 将您的提交移到新分支，例如在 shell 中使用 `git switch -c <branch>` |
| 您处于分离 HEAD 状态，或正在进行变基 | 检出一个分支，或完成变基 |

### 禁止提交或推送的拒绝规则

[拒绝规则](https://code.claude.com/docs/zh-CN/permissions.md#manage-permissions)（例如 `Bash(git push *)`）可能会禁止提交、推送或打开 Pull Request。如果设置该规则的人同意，请自行执行这些步骤。

监视同样需要 `git commit` 和 `git push`。如果该规则禁止了其中之一，请在再次运行 `/ship` 之前[将其移除](#a-tool-rule-or-hook-blocks-a-watch)。

### 您的 Pull Request 已经打开

以下这类消息表示 `/ship` 没有将较新的工作加入您已打开的 Pull Request：

| 消息 | 含义 | 处理方法 |
| :- | :- | :- |
| `/ship didn't commit your uncommitted work` | 原因包括公开仓库、已开启自动合并，以及正在进行合并或拣选（cherry-pick）。如果[无法启动监视](#no-watch-started)，审查会涵盖您未提交的工作。否则，审查不会涵盖这些工作，而您未推送的提交[可能会随 Claude 的下一次推送一起推送](https://code.claude.com/docs/zh-CN/ship-command.md#keep-working-while-a-watch-runs) | 如果消息给出了一行 `git push`，请自行提交该工作，然后运行那一行。否则，请在消息提示时再次运行 `/ship` |
| 在终端中显示 `Nothing pushed` 或 `Nothing committed or pushed`，并附有一句关于您未推送提交的说明 | `/ship` 未推送这些提交，例如因为其中某个文件的名称类似 `password.txt`。不会启动任何监视，并且本会话中针对该 Pull Request 正在运行的监视会结束 | 如果这些提交应当上传，请运行消息中的 `git push` 命令行。如果不应上传，请从每个未推送的提交中移除该文件。然后再次运行 `/ship` |

### GitHub Enterprise 和复刻

下表说明了 `/ship` 未创建 Pull Request 时的处理方法：

| 消息 | 处理方法 |
| :- | :- |
| `doesn't show a sign-in there` | 对于 GitHub Enterprise，请在 shell 中运行 `gh auth login --hostname HOST` |
| `can't tell that the remote` | 自行推送分支并创建 Pull Request |

如果从 fork 操作，请自行推送分支并创建 Pull Request，然后运行 `/ship`。若要启动监视，请确保您的检出目录中也有一个指向 Pull Request 目标仓库的远程仓库。

## 在 GitLab、Bitbucket 或 Azure DevOps 上使用 /ship

在 [GitLab、Bitbucket 或 Azure DevOps](https://code.claude.com/docs/zh-CN/ship-command.md#set-up-%2Fship-and-%2Fsteward) 上，如果看到有关登录的消息，请按照消息中列出的步骤操作。该消息可能以 `Sign in to GitLab so` 或 `git gave Claude Code no sign-in for` 开头。

如果消息提到 `gh` 或 GitHub，请在 shell 中运行 `git remote -v`。如果输出中列出了 github.com 上的远程仓库，`/ship` 和 `/steward` 会将该检出视为 GitHub 检出。如果您不需要该远程仓库，请将其移除，例如 `git remote remove upstream`。

### Claude Code 无法使用自托管服务器的 Web API

以下迹象可能表示 Claude Code 尚无法使用您的 GitLab 或 Bitbucket 服务器的 Web API：

| 消息 | 处理方法 |
| :- | :- |
| `gh can't read a pull request from this checkout` 或 `Claude can't see checks or comments on` | 在终端中[设置您的服务器](https://code.claude.com/docs/zh-CN/ship-command.md#connect-a-self-hosted-server) |
| `because it doesn't trust the server's certificate` | 例如，服务器的证书由您公司自己的证书颁发机构（CA）签发。将 [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/zh-CN/network-config#custom-ca-certificates) 设置为其 CA 文件，然后重启 Claude Code |

### /ship 没有自行提交或推送

如果消息以 `/ship didn't commit or push by itself` 或 `Nothing pushed:` 开头，其后的文字会说明原因。在 VS Code 和 Desktop 应用中，消息以 `/ship didn't commit or push anything` 开头。下次输入 `/ship` 或 `/steward` 时，请包含您指定过的任何基础分支，例如 `/ship origin/develop`。

| 消息 | 含义 | 处理方法 |
| :- | :- | :- |
| `A permission rule or a hook in this session applies` | 某条[权限规则](https://code.claude.com/docs/zh-CN/permissions.md#manage-permissions)会对 `git push` 等命令进行询问，或者某个针对 shell 命令的 [hook](https://code.claude.com/docs/zh-CN/hooks.md) 来自托管设置、Agent 或 skill 等来源 | 如果 Claude 在审查后提出推送，请接受，然后打开 Merge Request 或 Pull Request，并输入 `/steward`。否则，请[自行推送您的分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself)。某些 hook 还会[阻止监视](#a-tool-rule-or-hook-blocks-a-watch) |
| `Claude Code's network settings, your organization's policy` | 某项设置或策略阻止了 Web API 调用，例如 [`sandbox.network.deniedDomains` 中的主机](https://code.claude.com/docs/zh-CN/ship-command#where-your-gitlab-bitbucket-or-azure-devops-token-goes)，或不包含 `api.bitbucket.org` 的[托管域名允许列表](https://code.claude.com/docs/zh-CN/settings-reference.md#sandbox-network-allowmanageddomainsonly) | 对于网络设置，如果设置者同意，请更改它。否则，请[自行推送您的分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself) |
| `Nothing pushed: the sandbox is on` 或 `Claude Code's sandbox is on, and` | [沙箱](https://code.claude.com/docs/zh-CN/sandboxing.md)阻止了您的代码托管平台或监视 | 执行消息中给出的步骤，或[自行推送您的分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself) |
| `Claude Code's sandbox would stop the watch`，v2.1.352 之前 | 例如，[沙箱](https://code.claude.com/docs/zh-CN/sandboxing.md)已开启，且会话未处于自动模式 | 如果您未处于自动模式，请[切换到自动模式](https://code.claude.com/docs/zh-CN/permission-modes.md#switch-permission-modes)，然后再次运行 `/ship`。否则，请[自行推送您的分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself)，并在您的托管平台上跟进其检查和评论 |
| `may land merge request` 或 `may land pull request` | 您的 Merge Request 或 Pull Request 已经打开，托管平台可能会自行合并它，例如开启了自动合并时 | 为避免它在不包含您较新工作的情况下被合并，请在 GitLab 上关闭自动合并，或在 Azure DevOps 上取消自动完成。在 bitbucket.org 上，将该 Pull Request 从合并队列中移除。然后提交该工作，并在 shell 中运行 `git push <remote> <branch>` |
| `Couldn't reach`，或 `didn't answer, or it has no branches yet` | 例如，托管平台对您的远程仓库地址进行了重定向 | 在 shell 中运行 `git ls-remote <remote>`。如果它输出 `warning: redirecting to` 和一个地址，请使用该地址运行 `git remote set-url <remote>`，然后再次运行 `/ship`。否则，请按照消息中的步骤操作，或[自行推送该分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself) |

如果 `/ship` 在没有出现 `/ship didn't commit or push` 消息的情况下进入审查，且未提交任何内容，请[推送您的分支](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself)。原因包括：

* Claude Code 版本低于 v2.1.348
* 自托管服务器[其 Web API 无法被 Claude Code 使用](#claude-code-can’t-use-a-self-hosted-server’s-web-api)，或者您对[关于您服务器的问题](https://code.claude.com/docs/zh-CN/ship-command.md#connect-a-self-hosted-server)回答了 **No** 或 **Not now**
* gitlab.com、bitbucket.org 或 Azure DevOps 远程仓库的地址使用了 SSH 主机别名。请先将该远程仓库切换为其 `https` 地址，在 GitLab 上以 `.git` 结尾。
* 新分支，如果克隆中有多个远程仓库，或者您的[网络设置](https://code.claude.com/docs/zh-CN/ship-command.md#where-your-gitlab-bitbucket-or-azure-devops-token-goes)阻止了该主机
* 在 VS Code 或 Desktop 应用中，如果您的分支已在远程仓库上，则为项目中[针对 shell 命令的 hook](#a-tool-rule-or-hook-blocks-a-watch)。在您更改该 hook 之前，它还会阻止 `/steward`。
* 具有[受限监视](#your-session-has-a-limited-watch)的会话，例如使用 Claude API 密钥或 Amazon Bedrock 的会话

### 监视遗漏了检查或评论

以下消息表示 Claude 在 `/ship` 启动时或在[监视](https://code.claude.com/docs/zh-CN/ship-command.md#what-claude-does-during-a-watch)期间无法看到某项检查或某条评论。再次输入 `/steward` 时，请包含您使用过的任何[参数](https://code.claude.com/docs/zh-CN/ship-command.md#arguments-for-%2Fship-and-%2Fsteward)。

| 消息 | 处理方法 |
| :- | :- |
| `rejected your token`、`rejected your sign-in`、`refused access to this repository`、`refused git's saved` 或 `refused your saved sign-in` | 按照该消息下方的步骤替换您[保存的令牌](https://code.claude.com/docs/zh-CN/ship-command.md#sign-in-to-your-code-host)，或输入 `/steward` 获取这些步骤。然后重新输入最初输出该消息的 `/ship` 或 `/steward` 命令 |
| `Watch its comments yourself` | 在终端中再次输入 `/steward`。在 bitbucket.org 上，原因之一是令牌缺少某个作用域，因此如果系统要求您提供令牌，请[粘贴新令牌](https://code.claude.com/docs/zh-CN/ship-command.md#sign-in-to-your-code-host) |
| `Claude can't see checks or comments on` | 监视开始时，Claude Code 无法使用托管平台的 Web API。输入 `/ship terms`。如果它给出了原因，请修复该问题，然后再次输入 `/steward`。对于自托管服务器，请参阅 [Claude Code 无法使用自托管服务器的 Web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api)。在[其他类型的托管平台](https://code.claude.com/docs/zh-CN/ship-command.md#connect-a-self-hosted-server)（例如 Gitea）上，请自行关注检查和评论 |
| `Claude Code found no open` | 您的分支需要恰好有一个打开的 Merge Request 或 Pull Request，且它由您[保存的令牌](https://code.claude.com/docs/zh-CN/ship-command.md#sign-in-to-your-code-host)所属的账户创建、不是来自 fork。如果您的请求合并到另一个分支，请输入 `/ship stop`，然后输入 `/steward origin/<branch>`。否则，请创建一个合并到消息中所指分支的请求，或关闭多余的请求 |

如果 Claude 跳过了 bitbucket.org 或 Azure DevOps 上私有仓库中某位审阅者的评论，请[允许该审阅者](https://code.claude.com/docs/zh-CN/ship-command.md#add-a-reviewer-or-a-review-bot)。

### Claude 跳过了审查机器人的评论

要添加机器人，请输入 `/steward +` 及其名称。名称取决于您的托管平台：

* **GitHub**：其用户名，不含 `[bot]`
* **GitLab**：项目成员或 GitLab Duo 的用户名
* **bitbucket.org**：其显示名称，去掉空格和标点符号。在公共仓库中，该机器人必须是默认审阅者
* **Bitbucket Data Center**：其个人资料网址末尾的名称
* **Azure DevOps**：其登录电子邮件地址或账户 ID

### 您的会话只有受限监视

如果您的会话[无法使用 `/ship` 的提交和推送](https://code.claude.com/docs/zh-CN/ship-command#what-differs-by-code-host)，请[自行打开 Pull Request](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself)，然后输入 `/ship`。随后的监视会解决冲突并推送修复。它不支持回复、解决讨论串、重新运行、CI 日志、Azure DevOps 可选检查，也不支持添加审阅者或机器人。

在 gitlab.com、bitbucket.org 和 dev.azure.com 上，受限监视还可以读取检查和新评论，除非应用了 [HIPAA 配置](https://code.claude.com/docs/zh-CN/hipaa-setup.md)或设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`。为此，请在您的托管平台上创建令牌并将其保存在 git 中。此外，该监视在开始时还需要终端会话、HTTPS 远程仓库以及一个打开的 Pull Request。

## 未启动监视

监视是 Claude 在您的 Pull Request 上持续进行的工作，它在 `/ship` 的审查之后或您输入 `/steward` 时启动。在某些情况下，监视不会启动，Claude 会说明原因。其消息可能包含 `/steward didn't start.`、`I can't watch` 或 `is running on pull request`。

修复原因后，输入以下命令之一，并附上您指定过的任何基础分支：

* **`/ship`**：如果消息提示再次运行 `/ship`，或者您在 GitHub 上的分支没有 Pull Request
* **`/steward`**：在其他情况下使用，用于启动监视且不进行第二次审查。如果您的分支没有 Pull Request，请先[打开一个](https://code.claude.com/docs/zh-CN/ship-command.md#open-a-pull-request-yourself)

### 您的 Pull Request 或分支尚未准备好进行监视

首先检查 Pull Request 和您的检出目录：

| 原因 | 处理方法 |
| :- | :- |
| 在 GitHub 上，该分支没有 Pull Request，而 `/steward` 不会打开 Pull Request | 请参阅 [/ship 未提交或推送任何内容](#%2Fship-committed-or-pushed-nothing) |
| 此会话中未检出该 Pull Request 的分支 | 检出该分支 |
| 该 Pull Request 带有 [PR Steward](https://code.claude.com/docs/zh-CN/pr-steward.md) 的某个标签，例如 `claude-pr-steward-watching` | 要接管该 Pull Request，请[停止 PR Steward](https://code.claude.com/docs/zh-CN/pr-steward-pull-requests.md#start-or-stop-pr-steward-on-one-pull-request) 并拉取该分支 |

### 会话设置阻止了监视

会话的某些设置会阻止监视启动：

| 原因 | 处理方法 |
| :- | :- |
| 会话处于 `bypassPermissions` 模式 | [切换到计划模式以外的某个权限模式](https://code.claude.com/docs/zh-CN/permission-modes.md#switch-permission-modes) |
| `this session runs in the background` | 在包含该分支的检出目录中打开一个新终端，运行 `claude`，然后在其中输入 `/steward` |
| 关于某个 `on your PATH` 条目的消息，例如 `entry 2 of 9 on your PATH is empty (a stray colon)` | 将该条目从 `PATH` 中移除，或将其写为完整路径。请在 shell 的配置文件或 Windows 环境变量中，以及 Claude Code 设置中任何设置了 `PATH` 的 `env` 块中编辑 `PATH`。在原生 Windows 上，还需从任何 [hook](https://code.claude.com/docs/zh-CN/hooks.md#persist-environment-variables)、`~/.bashrc` 或 `~/.bash_profile` 中移除添加该条目的行，例如 `./node_modules/.bin`。退出 Claude Code，从新终端重新启动它，然后输入 `/steward` |
| 您的 `PATH` 包含检出目录内的某个文件夹。例如，当您激活位于检出目录中的 Python 虚拟环境，或通过 `npx` 或包脚本启动 `claude` 时，就会发生这种情况 | 要在不包含该文件夹的情况下启动会话，如果您使用了虚拟环境，请在 shell 中运行 `deactivate`，然后直接启动 `claude` |

### 工具、规则或 hook 阻止了监视

对 GitHub Pull Request 的监视需要 `gh`、`git commit` 和 `git push`，并且在项目的 hook 可能批准命令的情况下不会启动：

| 原因 | 处理方法 |
| :- | :- |
| `gh` 未安装或未登录 | 请参阅 [GitHub CLI 尚未就绪](#the-github-cli-isn’t-ready) |
| `this gh is too old for a watch` | 将 GitHub CLI 更新到 2.63 或更高版本，然后输入 `/steward` |
| 拒绝规则禁止了监视所需的命令，例如 `git push` | Claude 的消息会指出该命令以及包含该规则的设置。如果设置该规则的人同意，请在那里将其移除。要更改托管设置中的规则，请联系您的管理员 |
| 项目设置了一个可能批准命令的 hook，例如检出目录的 `.claude/settings.json` 中针对 shell 命令的 `PreToolUse` 或 `PermissionRequest` [hook](https://code.claude.com/docs/zh-CN/hooks.md) | 按照消息操作，该消息会指明相应文件并说明需要更改的内容 |

### 无法启动监视的情况

在以下情况下，`/ship` 仍然可以审查您的更改：

* 在原生 Windows 上，缺少 [Git for Windows](https://code.claude.com/docs/zh-CN/setup.md#install-on-native-windows)，或 Claude Code [早于 v2.1.339](https://code.claude.com/docs/zh-CN/setup.md#update-claude-code)
* 在 GitHub 上，Pull Request 是由其他人打开的
* 在 GitHub 上，您无法推送到 Pull Request 的目标仓库，并且其他人已发表评论或进行了审查。如果在监视运行期间发生这种情况，监视会结束

## 监视已停止

监视是 Claude 在您的 Pull Request 上持续进行的工作，它在 `/ship` 的审查之后或您输入 `/steward` 时启动。监视结束后，请查找以 `Stopped watching` 开头的行，其中给出了原因。

要重新启动监视，请输入该行给出的命令（如果有的话）。要检查监视是否仍在运行，请在 Claude 空闲时于终端会话中输入 [`/tasks`](https://code.claude.com/docs/zh-CN/ship-command#check-whether-a-watch-is-running)。

下表中的每个原因都可能出现在 `Stopped watching` 行中的 "because" 之后：

| 原因 | 发生的情况 |
| :- | :- |
| `the watch was cancelled` 或 `its check-in was cancelled` | 您在提示符处或 Claude 工作时按了 `Esc` 或 `Ctrl+C`，或者在 `/tasks` 中停止了该任务。Claude 的消息将其在 Pull Request 上的工作称为 check-in。用于关闭 `/tasks` 列表的 `Esc` 不会停止正在运行的监视 |
| `the watch couldn't go on` | 输入该行给出的命令。如果监视没有启动，Claude 会说明原因 |
| `a watch doesn't carry over when a session is resumed` | 运行监视的进程已结束，例如因为您关闭了终端。在 shell 中运行 `claude --continue` 会恢复对话，但不会恢复监视 |
| `you moved to another session` | `/clear`、`/resume` 或 `/branch` 可能会导致这种情况 |
| `another loop took its place` 或 `its check-ins were replaced` | 您启动了 `/loop` |
| `your new command took over this session` | 您再次运行了 `/ship` 或 `/steward` |
| `a deny rule now blocks a command that the watch runs`，或 `a deny rule now forbids a command that the watch runs` | 要查看该规则，请在终端会话中输入 `/permissions`，或查看您的[设置文件](https://code.claude.com/docs/zh-CN/settings.md#settings-files-and-who-they-affect)。请参阅[工具、规则或 hook 阻止了监视](#a-tool-rule-or-hook-blocks-a-watch) |
| `the watch reached its time limit` | 已过去大约七天 |
| `Claude's last turn` 或 `the watch had no next check-in set` | Claude 在其上一轮次中没有设置下一次 check-in。例如，该轮次以错误结束，或者您拒绝了权限提示。如果该行显示 `Fix that first`，请修复其上方的错误。要重新启动监视，请输入该行给出的命令。在 v2.1.339 之前，该行显示 `the watch stalled`，而在 v2.1.331 之前显示 `no next check-in was set` |
| `this session is in plan mode` | [退出计划模式](https://code.claude.com/docs/zh-CN/permission-modes.md#switch-permission-modes)，然后输入该行给出的命令 |
| `this session runs in the background` | 在包含该分支的检出目录中打开新终端，运行 `claude`，然后输入该行给出的命令 |
| `you asked` | 您输入了 `/ship stop` 或 `/steward stop` |
| `a file that gh, git, or /steward relies on changed` | 请参阅[监视所依赖的文件已更改](#a-file-that-the-watch-relies-on-changed) |
| `a file that git or /steward relies on changed` | 请参阅[监视所依赖的文件已更改](#a-file-that-the-watch-relies-on-changed) |

当某一行给出两种措辞时，第二种是 v2.1.331 之前的措辞，除非该行注明了其他版本。

`Nothing to stop. This session isn't watching a pull request` 或 `No pull request is being watched in this session` 表示您输入了 `/ship stop` 或 `/steward stop`，但没有正在运行的监视。请向上滚动查找 `Stopped watching` 行。

### 监视所依赖的文件已更改

当有操作更改了 `gh`、`git` 或 `/steward` 所依赖的文件时，监视会结束。请检查以下这类文件是否有更改：

* **Git 的设置**：`git push -u`、`git branch -u` 和 `git remote add` 会更改它们。VS Code 等编辑器在打开仓库或您切换回仓库时，也可能会向 `.git/config` 添加设置
* **`.claude/settings.local.json`**：当您对权限提示选择 "Yes, and don't ask again" 时，Claude Code 会写入此文件

检查该更改，然后输入 `Stopped watching` 行给出的命令以重新启动监视。

## 监视期间的消息

以下消息会在监视期间出现在您的会话中：

| 消息或您看到的内容 | 处理方法 |
| :- | :- |
| `Claude Code did not run this` 或 `Not run · permission denied` | Claude 尝试了某个步骤，但[监视的限制](https://code.claude.com/docs/zh-CN/ship-command.md#what-claude-code-blocks-during-a-watch)或您的某个规则或 hook 拒绝了它。当监视已经结束时，也会出现此消息。Claude 的消息将这些限制称为“the fence” |
| `In this session there's a way around`，后跟 `the watch's limits`、`these limits` 或 `my limits` | 您会话中的某项设置（例如规则、hook、插件或沙箱）允许某些命令绕过[监视的限制](https://code.claude.com/docs/zh-CN/ship-command.md#what-claude-code-blocks-during-a-watch)。消息后面的文本会指出是哪一项。要查看您的规则，请在终端会话中输入 `/permissions`，或查看您的[设置文件](https://code.claude.com/docs/zh-CN/settings.md#settings-files-and-who-they-affect)。如果想在做决定期间结束监视，请输入 `/steward stop` |
| 诸如 `1 comment not read (no write access, or a bot that you haven't named)` 的行 | Claude [跳过了一条评论](https://code.claude.com/docs/zh-CN/ship-command.md#add-a-reviewer-or-a-review-bot)。打开消息中的链接即可阅读该评论。对于您希望 Claude 读取其评论的机器人，请输入 `/steward +` 加上[其名称](#claude-skips-a-review-bot’s-comments)。对于您认同的某人的评论，请告诉 Claude 要修改什么；如果是 bitbucket.org 或 Azure DevOps 上的私有仓库，也可以[允许该审阅者](https://code.claude.com/docs/zh-CN/ship-command.md#add-a-reviewer-or-a-review-bot) |
| `gh couldn't say where the pull request's head and base stand` | Claude Code 拒绝了 Claude 的某次推送。要查看 `gh` 自身的错误，请在 shell 中运行 `gh pr view`。在 v2.1.331 之前，一个原因是 GitHub CLI 的版本低于 2.63。在 shell 中运行 `gh --version` 进行检查。更新它，然后输入 `/steward` 以重新启动监视 |
| 在您按下 `←` 或输入 `/background` 后出现 `A watch is on`、`The watch's limits still hold`，或 `/ship is still starting`（或 `/steward` 的相同消息） | 监视进行期间，Claude Code 不会将会话移至后台。要移至后台，请先执行消息中指出的步骤，例如输入 `/steward stop` 以结束监视 |
| 会话中出现 `Claude resuming /loop wakeup` 或 `/steward --tend` | 当 Claude 在监视期间检查 Pull Request 时，Claude Code 会输入这些内容。您可以照常继续工作 |
| `has stalled` | Claude 已停止检查。如果会话保持空闲，监视会在一小时内结束。如果您在消息中看到 `Fix that first`，请修复其上方的错误。要重新启动监视，请输入消息中的命令，例如 `/steward 41` |
| `is waiting. Claude's last turn` 或 `is still waiting on an error` | 如果消息指出登录或访问失败，请先[查找其上方的错误](https://code.claude.com/docs/zh-CN/errors.md)并进行修复。要立即重试，请向 Claude 发送一条消息，这[可以在该轮次中解除监视的限制](https://code.claude.com/docs/zh-CN/ship-command.md#when-a-watch-can-lead-to-a-merge)。您也可以输入 `/steward` 来[重新启动监视](https://code.claude.com/docs/zh-CN/ship-command.md#stop-or-restart-a-watch)。如果您在错误修复之前输入 `/steward`，可能会出现 `has stalled` 消息 |
| `terminal prompts disabled` 或 `Cannot prompt because user interactivity has been disabled` | Git 需要远程仓库的登录信息，但无法向您询问。要解决此问题，请[为监视保存 git 登录信息](#save-a-git-sign-in-for-a-watch) |

### 为监视保存 git 登录信息

如果 git 在监视期间无法向您询问登录信息，请保存一个 git 无需询问即可使用的登录信息。在您的检出目录中打开第二个终端，然后根据您看到的消息和主机运行相应的 shell 命令：

* **GitHub 上的 `terminal prompts disabled`**：运行 `gh auth setup-git`，这会将 git 设置为对您在 GitHub 上的所有仓库使用您的 `gh` 登录信息
* **其他主机上的 `terminal prompts disabled`**：运行 `git config credential.helper` 检查是否有凭据助手。如果它没有输出任何内容或输出 `cache`，请运行 `git help credentials` 选择一个能保留您登录信息的助手，然后运行 `git config --global credential.helper <helper>`。Git 的 `store` 助手会将其以未加密形式保存在磁盘上。然后，即使之前已经设置了助手，也请运行 `git push --dry-run --no-verify origin HEAD`，并在 git 询问时登录
* **`Cannot prompt because user interactivity has been disabled`**：git 已经有凭据助手，因此请运行 `git push --dry-run --no-verify origin HEAD`，并在 git 询问时登录

当您设置助手时，[监视会结束](#a-file-that-the-watch-relies-on-changed)。如果您运行了 `gh auth setup-git` 或设置了助手，或者监视已经停止，请在 Claude Code 输入框中输入 `/steward` 重新开始监视。请再次指定您之前指定的任何 `+botname` 或基础分支。

## 意料之外的 Pull Request 结果

当 `/ship` 已运行，而代码托管平台上或仓库中出现了让您意外的情况时，请从这里开始排查：

| 您看到的内容 | 原因及处理方法 |
| :- | :- |
| Pull Request 的标题或提交信息是类似 `Update greet.py and 1 more` 的一行文字 | 当 Claude 无法根据会话中的对话撰写标题时，`/ship` 会改用这样的一行文字，例如在您未讨论过该更改的会话中。请在代码托管平台上编辑标题和描述。下次请在您进行更改的会话中运行 `/ship`，或者先在默认分支以外的分支上自行提交您的工作 |
| Claude 在您看到之前就推送了提交或回复了审查者 | 在自动模式下，或者在您的规则或沙箱允许某个命令的情况下，监视就是这样工作的。请参阅[让 Claude 先与您确认](https://code.claude.com/docs/zh-CN/ship-command.md#ask-claude-to-check-with-you-first) |
| 新的未提交更改没有进入已打开的 Pull Request | 请参阅[您的 Pull Request 已经打开](#your-pull-request-is-already-open) |
| `Not in the commit:`，后跟 `CLAUDE.md` 或 GitHub Actions 工作流等文件 | 要将该文件添加到 Pull Request 中，请在 Pull Request 打开后，在该 Pull Request 的分支上提交它。然后在您的 shell 中[运行 `git push origin <branch>`](https://code.claude.com/docs/zh-CN/ship-command#keep-working-while-a-watch-runs) |
| `git pull` 或 `git push` 要求指定上游分支 | `/ship` 不会设置上游。请指定远程和分支，例如 `git push origin <branch>`。设置上游会更改 git 的设置，这会[结束正在运行的监视](https://code.claude.com/docs/zh-CN/ship-command.md#keep-working-while-a-watch-runs) |

## 自定义的 /ship 或 /steward 命令停止加载

这些消息与某个自定义 skill 或命令有关。其名称是内置命令保留的名称之一，例如 `ship`、`ship-local` 或 `steward`：

| 消息 | 处理方法 |
| :- | :- |
| `Not loaded: your /ship`、`Not loaded: a custom /ship` 或 `Not loaded: custom /ship, /steward` | 重命名该自定义 skill 或命令，然后重新启动 Claude Code |
| `Nothing started. A custom /ship isn't loaded`，或针对 `/steward` 的相同消息 | 要运行内置命令，请再次输入同一行。要运行自定义命令，请将其重命名，然后重新启动 Claude Code |

请保持仓库中的 `.claude/skills/steward/SKILL.md` 原样，因为 PR Steward 和监视会将其作为指令读取。这两条消息都不会将此文件计算在内，因此提及 `/steward` 的消息指的是另一个 skill 或命令。

### 无需重命名即可保留自定义的 /ship 或 /steward

如果您已经创建了名为 `/ship` 或 `/steward` 的自定义 skill 或命令，并且不希望内置版本覆盖它，可以关闭内置版本。为此，请使用 `CLAUDE_CODE_DISABLE_SHIP` 环境变量，它会同时关闭这两个命令，并且需要 Claude Code v2.1.331 或更高版本。在设置它之前，请在 `skillOverrides` 下[删除您的命令的所有 `"off"` 条目](#a-skilloverrides-entry-turns-off-%2Fship-or-%2Fsteward)。

将此 [`env`](https://code.claude.com/docs/zh-CN/settings-reference#env) 条目添加到您的[用户设置文件](https://code.claude.com/docs/zh-CN/settings.md#settings-files-and-who-they-affect)，或添加到项目的 `.claude/settings.json` 中（适用于在其顶层文件夹中启动会话的所有人），然后重新启动 Claude Code：

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_DISABLE_SHIP": "1"
  }
}
```

如果只想关闭内置的 `/ship` 而保留 `/steward`，请改为在设置文件的 `skillOverrides` 下设置 `"ship-local": "off"`，然后重启 Claude Code。需要 Claude Code v2.1.333 或更高版本。

要检查您的命令是否已加载，请在 Claude Code 输入框中输入 `/`，并查找其描述或第一行。

如果您的命令名为 `steward`，且仓库中有 `.claude/skills/steward/SKILL.md` 文件，请查看[实际运行的是哪一个](https://code.claude.com/docs/zh-CN/skills.md#resolve-skills-that-share-a-name)。

## 相关资源

* [`/ship` 和 `/steward`](https://code.claude.com/docs/zh-CN/ship-command)：这些命令的作用、如何运行它们，以及监视期间对 Claude 的限制
* [权限模式](https://code.claude.com/docs/zh-CN/permission-modes.md)：自动模式和其他权限模式
* [Hooks](https://code.claude.com/docs/zh-CN/hooks.md)：`PreToolUse` 和 `PermissionRequest` hook
