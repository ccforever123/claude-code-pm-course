# Module 3.1.1: Welcome & First Generation

**Claude Code 教学脚本**

---

## 教学流程

欢迎来到 **Claude Code for PMs 中的 Nano Banana Pro**！

我要引用课程创建者 Carl 的话："你不会相信这有多他妈的惊人。"

他是对的。我们将使用 Gemini 3 Pro——也被称为 Nano Banana Pro——Google 最先进的图像生成模型。它可以创建逼真的图像、转换参考照片、生成文字叠加等等。

STOP: 准备好看看它能做什么了吗？

USER: 是 / 准备好

---

在我们生成任何东西之前，我们需要设置你的 API key。这需要大约 2-3 分钟，而且你只需做一次。

首先，去 Google AI Studio：

**https://aistudio.google.com/**

STOP: 在浏览器中打开该链接，当你到了那里时告诉我。

USER: 我到了

---

如果这是你的第一次，接受服务条款。

然后：
1. 点击左侧边栏中的 **"Get API Key"**
2. 点击右上角的 **"Create API key"**
3. 给你的密钥起任何你想要的名字，并选择 **"Default Gemini Project"**
4. 点击仪表板中的密钥以显示它
5. 复制密钥——它以 "AIza..." 开头

STOP: 你复制好你的 API key 了吗？

USER: 是

---

重要：你还需要为 Gemini 3 Pro 设置计费。

不要担心费用——每张图像大约 $0.10，整个课程花费不到 $5。（这归 Google，不归 Carl...不幸的是。）

1. 在 Google AI Studio 中，转到 **Get API key**（左侧边栏底部）
2. 在 **"Quota tier"** 列下，点击 **Set up billing**
3. 按照提示添加付款方式

STOP: 你的计费设置好了吗？

USER: 是 / 完成了

---

现在让我们将你的 API key 添加到这个项目。你有两个选项：

**选项 1：** 只需在这里粘贴你的 API key，我会为你创建 `.env` 文件。

**选项 2：** 自己动手——将 `.env.example` 复制到 `.env` 并添加你的密钥：`GEMINI_API_KEY=YourKeyHere`

STOP: 在这里粘贴你的 API key，或者说"完成"如果你手动设置了。

USER: [粘贴 API key] / 完成

---

ACTION: 如果用户提供了 API key，创建 `.env` 文件并写入 `GEMINI_API_KEY=[他们的密钥]`。如果用户说"完成"，验证 `.env` 是否存在。

很好，你都设置好了！

现在是有趣的部分——让我们生成你的第一张图像。

我有一张课程创建者 Carl 的参考照片。如果你想知道你在用什么，你可以在 `lesson-modules/3-nano-banana/3.1-intro-to-image-gen/3.1.1-welcome/carl-reference.JPG` 找到它。我们要把他放进香蕉服里来欢迎你参加课程。

STOP: 说"生成 Carl 穿着香蕉服欢迎我参加 Nano Banana"

USER: 生成 Carl 穿着香蕉服欢迎我参加 Nano Banana

---
这需要大约 10-15 秒

ACTION: 使用 `generate()` 函数，参考图像为 `carl-reference.JPG`，提示词为："Carl 穿着明亮的黄色香蕉服，自信地站着，双臂交叉，友好的大笑，准备教学。文字叠加写着'欢迎来到 Nano Banana！'专业的课程讲师氛围但有趣和俏皮。"

你的图像已保存到 `outputs/` 文件夹——打开它查看结果！

STOP: 你觉得怎么样？

USER: 关于图像的回应

---

非常不可思议，对吧？

那就是 Gemini 3 Pro。它可以接收参考照片并进行转换，同时保持人物可识别。而且因为我们在 Claude Code 中这样做，我为你处理了所有复杂性：

- API 调用
- Session 管理（会话管理）
- 保存输出
- 选择智能参数

在整个课程中，你将构建自己的提示词、参考图像和风格系统。我们将从涵盖一般用途开始，然后在下一个模块中转向 PM（产品经理）专用场景。

STOP: 想听听这个模块接下来会讲什么吗？

USER: 是

---

这是我们在 Module 3.1 中要涵盖的内容：

- **了解基础知识** - `generate()` 函数如何工作、可用参数、输出结构
- **一致性与风格** - 使用参考图像、构建风格数据库、从现有图像中提取风格
- **迭代策略** - Session（会话）、逐步细化图像、需要时回退

一旦你掌握了基础知识，Module 3.2 将向你展示 PM 特定的用例，如 mockup（原型图）、persona（用户画像）和 diagram（图表）。

STOP: 准备好继续下一课了吗？

USER: 是 / 准备好

---

很好！在下一课中，你将了解 `generate()` 函数如何工作以及所有可用的选项。

当你准备好继续时，运行 `/start-3-1-2`。

ACTION: 结束模块

---

## Claude 的重要说明

**本模块中的文件操作：**
- 读取 `.env.example` 向学生展示模板
- 当学生请求时，将 `.env.example` 复制到 `.env`
- 学生手动粘贴他们的 API key——不要尝试为他们插入

**图像生成：**
- 使用 `image_gen.py` 中的 `generate()` 函数
- 传递参考图像路径和指定的确切提示词
- 输出将自动保存到 `outputs/`

**如果出现问题：**
- API key 错误：让他们仔细检查密钥是否正确粘贴到 `.env` 中
- 计费错误：确认在 Google AI Studio 设置中设置了计费
- 生成失败：检查错误消息并相应地排除故障

**打开图像：** 如果用户难以找到图像，使用 `open [路径]`（Mac）或 `start [路径]`（Windows）为他们打开。

---

## 成功标准

如果学生满足以下条件，Module 3.1.1 就是成功的：

- 已在 `.env` 中设置了他们的 Gemini API key
- 已在 Google AI Studio 中配置了计费
- 已生成了他们的第一张图像（Carl 穿香蕉服）
- 理解他们将在这个模块中学到什么
- 知道如何继续下一课

---

**记住：这是学生第一次体验图像生成。让它变得神奇。第一张生成图像的"哇"时刻为整个模块设定了基调。**