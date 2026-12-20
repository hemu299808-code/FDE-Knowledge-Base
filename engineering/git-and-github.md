# Git 与 GitHub

### 推送时报 403 "Permission denied to <另一个账号>"：Windows 凭据管理器存的是别的账号
- **规则**：不改全局设置，只给当前仓库指定用 GitHub CLI 的登录身份：
  ```bash
  git config --local credential.https://github.com.helper ""
  git config --local --add credential.https://github.com.helper '!gh auth git-credential'
  ```
- **为什么**：同一台电脑上登录过多个 GitHub 账号时，git 会默认用凭据管理器里存的那个，而它不一定是仓库的主人。
- 来源：Project-Portfolio · 2026-12-17

### 提交记录显示的作者，取决于本机的 `user.name` 设置
- **规则**：每个仓库单独设置作者：`git config --local user.name` 和 `user.email`。邮箱用 GitHub 提供的 noreply 地址（`<数字ID>+<用户名>@users.noreply.github.com`），不要暴露私人邮箱。
- **为什么**：全局设置可能是另一个账号的名字，导致提交记录显示成别人。
- 来源：Project-Portfolio · 2026-12-20

### 密钥永远不进仓库
- **规则**：`.gitignore` 里写 `.env` 和 `.env.*`，再用 `!.env.example` 把模板文件放出来；每次提交前搜索一遍 `sk-` 这类像密钥的字符串。万一提交了，**先到厂商控制台作废密钥**，再处理 git 记录。
- 来源：Project-Portfolio · 2026-12-17

### 审核 PR 时，在临时工作目录里跑测试
- **规则**：用 `gh pr checkout` 或 `git worktree` 把 PR 的代码拉到一个临时目录，在里面建虚拟环境、装依赖、跑代码检查和测试，看完就删。
- **为什么**：不会弄乱自己正在用的工作目录。
- 来源：Project-Portfolio · 2026-12-17

### Windows 上的 "LF will be replaced by CRLF" 警告不用担心
- **规则**：这是 Windows 和 Linux 的换行符不同导致的提示，不影响内容。想统一的话，可以加一个 `.gitattributes` 文件。
- 来源：Project-Portfolio · 2026-12-20

### 仓库名里不能有空格
- **规则**：GitHub 会把空格换成 `-`，比如 "Project Portfolio" 会变成 `Project-Portfolio`。
- 来源：Project-Portfolio · 2026-12-17
