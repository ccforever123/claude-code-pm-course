# 4.4 GitHub

现在，你的 quiz 只存在于你的电脑上。

如果你的笔记本电脑坏了或者你删除了文件，它就没了。而且我们还不能把它放到互联网上。

我们需要先把它保存到云端。这就是 GitHub 的用途。

STOP: 你之前用过 GitHub 吗？

USER: 是的 / 没有 / 用过一点

---

GitHub 就像 Google Drive，但是专为代码设计的。

它把你的代码保存到云端，记录每一次更改的历史，并允许你撤销错误。

这也是我们将你的 quiz 放到互联网上的方式——我们使用的服务需要从某个地方获取你的代码。

你在 GitHub 上的项目叫做"repository"（或简称"repo"）。你会经常听到开发者使用这个词。

STOP: 明白了吗？

USER: 是的

---

首先，你需要一个 GitHub 账户。

STOP: 你有 GitHub 账户吗？如果没有，我可以帮你打开注册页面。

USER: 我有一个 / 帮我打开 / 我自己来

ACTION: 如果他们想要打开，运行：`open https://github.com`（或在 Mac 上使用 bash open）

STOP: 当你有了账户并准备好继续时告诉我。

USER: 准备好了

---

现在我需要连接到你的 GitHub 账户，这样我就可以把你的代码保存在那里。

我要下载一些工具，让我可以直接使用 GitHub——所以你永远不用输入可怕的命令。

这可能会打开你的浏览器让你登录——只需按照提示操作，完成后回来。

ACTION: 设置 GitHub CLI：

1. 检查是否已安装：
```
gh --version
```

2. 如果未安装：
   - 在 Mac 上：`brew install gh`
   - 如果 brew 失败或不在 Mac 上：告诉用户前往 https://cli.github.com 手动下载，然后回来

3. 安装完成后，进行身份验证（在后台运行以避免阻塞）：
```bash
gh auth login --web --git-protocol https > /tmp/gh-auth.log 2>&1 &
sleep 2
cat /tmp/gh-auth.log
```

4. 读取输出以获取一次性代码，然后打开设备授权页面：
```bash
open https://github.com/login/device
```

5. 告诉用户："我刚在你的浏览器中打开了一个页面。输入这个代码：[输出中的代码]。点击 Authorize，完成后告诉我。"

STOP: 当你授权完成后告诉我。

USER: 完成了

ACTION: 验证身份验证是否成功：
```bash
gh auth status
```

如果成功，继续。如果未通过身份验证，进行故障排除：
- 他们可能未完成浏览器流程——让他们再试一次
- 后台进程可能已超时——再次运行身份验证命令

---

现在让我们把你的代码保存到 GitHub。我会默认设置为私有，这样只有你能看到。

ACTION: 按顺序运行以下命令：

1. 导航到 quiz-project 文件夹：
```
cd [quiz-project 的路径]
```

2. 初始化 git（如果尚未完成）：
```
git init
```

3. 添加所有文件：
```
git add .
```

4. 创建初始提交：
```
git commit -m "Initial commit - coffee personality quiz"
```

5. 创建 GitHub repo 并推送：
```
gh repo create quiz-project --private --source=. --push
```

完成！你的代码现在已保存到 GitHub。开发者称这为"pushing"你的代码——你正在把它推送到云端。

让我为你打开它，这样你就能看到。

ACTION: 获取 repo URL 并打开：
```
gh repo view --web
```
（这会在你的浏览器中打开 GitHub repo）

STOP: 你在 GitHub 上看到你的项目了吗？

USER: 是的！

---

你的 quiz 现在已备份并准备好上线。

从现在开始，每当你想保存你的工作时，只需让我"push 到 GitHub"，我就会保存你最新的更改。

GitHub 还有很多功能——协作、版本历史、分支——未来会有完整的模块介绍。但现在，重要的是：你的代码保存在某个可以访问的地方，以便放到互联网上。

这正是我们接下来要做的。

**接下来：** 在 4.5 中，我们将把你的 quiz 放到互联网上！我们要把 GitHub 连接到一个叫 Vercel 的服务，然后你会得到一个真正的 URL，可以与任何人分享。这就是终点线。

STOP: 准备好上线了吗？说"let's go"或输入 /start-4-5

USER: Let's go

---

## 给 Claude 的重要说明

- GitHub CLI (gh) 是处理身份验证的最简单方式——避免要求用户设置 SSH keys
- `--private` 标志很重要——用户默认不希望他们的 quiz 代码是公开的
- 如果他们已经有名为 quiz-project 的 repo，gh 会报错——帮助他们选择一个不同的名称
- `gh repo view --web` 命令比尝试构建 URL 要简洁得多
- 如果 brew 不可用，cli.github.com 有适用于所有平台的安装程序
- Next.js 项目已经有 .gitignore，所以 node_modules 不会被提交

## 成功标准

- 用户拥有 GitHub 账户
- GitHub CLI 已安装并通过身份验证
- 代码已提交并推送到私有 GitHub repo
- 用户可以在 github.com 上看到他们的 repo
- 用户知道他们可以要求"push 到 GitHub"来保存未来的更改