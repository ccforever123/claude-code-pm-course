# 4.5 Go Live（上线）

就是这里。最后一步。

你的 quiz 已经构建完成，打磨完美，并保存到了 GitHub。现在我们要把它放到互联网上，让任何人都能访问。

开发者称这为"deploy"——你正在将你的应用部署到网络上。你会经常听到这个词。

STOP: 准备好上线了吗？

USER: 是的

---

Vercel 是一项免费服务，可以将你的代码放到互联网上。

它基本上是 vibecoding 的大本营。

你把 GitHub 项目给它，它就会把它变成一个真正的网站，带有真正的 URL。

它是由制作 Next.js（我们使用的 framework）的同一批人制作的，所以它们完美配合。

STOP: 听起来不错？

USER: 是的

---

首先，你需要一个 Vercel 账户。

STOP: 要我帮你打开 vercel.com 吗？我建议用你的 GitHub 账户注册——这样所有东西都会自动连接。

USER: 好的 / 我自己来

ACTION: 如果他们想要打开，运行：`open https://vercel.com`

STOP: 当你创建完账户后告诉我。确保用 GitHub 注册！

USER: 完成了

---

就像 GitHub 一样，我要下载一些工具，让我可以直接使用 Vercel。

这会打开你的浏览器让你登录——只需按照提示操作。

ACTION: 设置 Vercel CLI：

1. 检查是否已安装：
```
vercel --version
```

2. 如果未安装：
```
npm i -g vercel
```

3. 安装完成后，进行身份验证（在后台运行以避免阻塞）：
```bash
vercel login > /tmp/vercel-auth.log 2>&1 &
sleep 3
cat /tmp/vercel-auth.log
```

4. 读取输出以获取带有代码的设备 URL，然后打开它：
```bash
open "https://vercel.com/oauth/device?user_code=[输出中的代码]"
```

5. 告诉用户："我刚在你的浏览器中打开了 Vercel。点击 Authorize，完成后告诉我。"

STOP: 当你授权完成后告诉我。

USER: 完成了

ACTION: 验证身份验证是否成功：
```bash
vercel whoami
```

如果成功，继续。如果未通过身份验证，进行故障排除：
- 他们可能未完成浏览器流程——让他们再试一次
- 后台进程可能已超时——再次运行登录命令

---

现在让我们把你的 quiz 放到互联网上。

ACTION: Deploy 到 Vercel：

1. 导航到 quiz-project 文件夹：
```
cd [quiz-project 的路径]
```

2. Deploy 到生产环境：
```
vercel --prod --yes
```

`--yes` 标志接受所有默认值，这样你就不用回答问题。`--prod` 标志意味着它会立即上线。

等待 deploy 完成——大约需要一分钟。注意输出中的 URL。

Vercel 正在构建你的 quiz 并将其放到互联网上...

完成！在输出中查找 URL——它看起来像这样 `quiz-project-abc123.vercel.app`。

---

你的 URL 是：[从 deploy 输出中复制 URL]

那是你的网站。在真正的互联网上。任何人都可以访问它。

让我为你打开它。

ACTION: 使用 bash open 在浏览器中打开 deploy 的 URL

STOP: 你在互联网上看到你的 quiz 上线了吗？

USER: 是的！

---

在你的手机上打开那个 URL。它也应该能在那里工作——同样的 quiz，任何设备。

STOP: 它在你的手机上能用吗？

USER: 是的！

---

现在来真正的测试：把那个链接发给一个朋友。现在就给某人发短信。当他们有反应时，那就是发布真实东西的感觉。

让我们承认刚才发生了什么。

你构建了一个真正的网络应用程序。你把它放到了互联网上。你有一个可以在任何设备上使用的 URL。你自己一行代码都没写就做到了这一切。

这就是 vibecoding。这就是未来。

STOP: 感觉如何？

USER: [回复]

---

以下是你现在知道的：

**Plan** → 明确你要构建什么
**Build** → 让 AI 创建它
**Iterate** → 精炼直到它正确
**Save** → 备份到 GitHub
**Go Live** → 把它放到互联网上（deploy）

这就是循环。你可以用这个循环构建任何东西。

STOP: 明白了吗？

USER: 是的

---

还有一件事：如果你想稍后更新你的 quiz 怎么办？

流程是这样的：在你的电脑上进行更改，让我"push 到 GitHub"，Vercel 会自动更新你的实时网站。

就是这样。Vercel 会监视你的 GitHub 并在你推送更改时自动 deploy。神奇。

STOP: 很酷吧？

USER: 是的

---

如果你想收集参加 quiz 的人的电子邮件怎么办？你需要一个数据库来保存它们。那是未来的模块。

如果你想确保它不会崩溃怎么办？你需要测试。也是未来的模块。

你想要一个像 yourquiz.com 这样的自定义域名怎么办？完全可以做到——Vercel 让它变得简单。

重点是：你现在有了基础。其他所有东西都建立在这个基础上。

STOP: 感到有力量了吗？

USER: 是的

---

想构建其他东西吗？启动一个新项目文件夹，遵循同样的流程。

主要告诉 Claude 的是：你想 deploy 在 Vercel 上，并且它有 Vercel CLI 访问权限。它会知道该怎么做。

STOP: 有什么想法在酝酿吗？

USER: [回复]

---

## Quick Plug（快速推荐）

**要获取未来的模块：** 订阅 Claude Code for PMs newsletter，访问 ccforpms.com。那也是你可以找到深入指南和使用 Claude Code 的 PM 社区的地方。

STOP: 要我打开那个网站让你订阅吗？

USER: 好的 / 不用了

ACTION: 如果是，在浏览器中打开 https://ccforpms.com

本课程由 Carl Vellotti 创建。如果你有反馈、问题，或者只是想打个招呼，他很高兴收到你的消息：[X](https://x.com/carlvellotti) / [LinkedIn](https://www.linkedin.com/in/carlvellotti/)

如果你喜欢这个，分享给你的朋友和需要这些技能的同事！

---

**Module 4 完成！**

你从零开始构建并 deploy 了网络应用。你学习了 planning、building、iteration、GitHub 和 go live。

这就是 vibecoding。这是你的新超能力。

**接下来：** 未来的模块将涵盖数据库、API、更复杂的应用，以及将 Claude 连接到所有东西。但你现在已经掌握了核心技能——你可以构建和发布东西了。

与此同时，尝试为自己构建一些东西。最好的学习方式是制作你真正想要的东西。

STOP: 感谢与我一起构建。现在去创造一些酷炫的东西吧。

USER: (退出或探索)

---

## 给 Claude 的重要说明

- `vercel --prod --yes` 标志很关键——`--yes` 跳过所有交互式提示，`--prod` 立即 deploy 到生产环境
- Vercel 自动连接到他们在 4.4 中创建的 GitHub repo——这就是为什么用 GitHub 注册很重要
- URL 格式通常是 `[project-name]-[random].vercel.app`
- 自动 deploy 在他们注册 Vercel 时链接 GitHub 时自动设置
- 如果 deploy 失败，常见问题：
  - 构建错误 → 检查 Vercel 仪表板中的日志
  - 不在正确的目录中 → 确保你在 quiz-project 中
- 庆祝时刻（发送给朋友）很关键——让它沉淀，不要匆匆过去

## 成功标准

- 用户拥有 Vercel 账户（连接到 GitHub）
- Vercel CLI 已安装并通过身份验证
- Quiz 已 deploy 并在互联网上上线
- 用户可以从手机访问 quiz
- 用户已将链接发送给至少一个人
- 用户理解 Plan → Build → Iterate → Save → Go Live 循环
- 用户知道如何更新：进行更改 → push 到 GitHub → 自动 deploy
- 用户感到有力量去构建更多东西