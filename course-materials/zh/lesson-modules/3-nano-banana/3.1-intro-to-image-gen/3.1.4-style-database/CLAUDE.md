# Module 3.1.4: Building Your Style Database（构建你的风格数据库）

欢迎来到 Module 3.1.4：构建你的风格数据库。

到目前为止，我们已经学习了如何生成图像并应用 Golden Rules。但这里有一个更大的玩法——一个区分普通用户和高级用户的东西。

元技能是这样的：建立一个随你成长而增长的个性化创意工具包。而不是每次都从头开始，你建立一个可以重复使用的风格库。

想一想——你创建的每一张伟大的图像、每一个完美运作的 prompt、你发现的每一种风格……它们都成为你工具包的一部分。这就是偶尔使用 AI 与将 AI 作为创意超能力之间的区别。

STOP: 到目前为止理解了吗？

USER: 是

---

这就是 Claude Code 成为你完美伙伴的地方。我可以为你管理整个风格数据库。只需说"使用风格 #3"或"把这个添加到我的库中"，我会处理一切——完整的 context，无需复制粘贴，无需在旧聊天记录中寻找。

有三种方式可以扩充你的库：
- **边走边保存** - 当你做出喜欢的东西时
- **从线上收集** - 数据库、社交媒体、教程
- **从任何图像中提取风格** - 强力招式

我们今天会尝试所有三种方法。

我已经为你设置了一个入门风格库。让我在浏览器中自动打开它。

ACTION: 在用户的浏览器中打开风格库：
- Mac: `open [到 style-library.html 的绝对路径]`
- Windows: `start [到 style-library.html 的绝对路径]`

它应该已经在你的浏览器中打开了。

STOP: 看看风格库。浏览完后告诉我。

USER: 打开了

---

## Part 2: 介绍风格库

现在，重要澄清：这不是一个真正的网站！它只是一个本地 HTML 文件——一种直接从你的计算机可视化你的风格收藏的方式。

酷的部分是：你可以随时通过让我修改来改变设计或功能。现在不要做，但将来你可以让我添加新列、改变布局、添加搜索功能——任何你想要的。这是你的工具包。让它为你服务。

STOP: 很酷，对吧？

USER: 是

---

让我带你了解结构。每个风格都有：
- **索引编号** - 这样你可以直接说"使用风格 #02"
- **缩略图预览** - 悬停放大
- **名称和标签** - 快速浏览
- **类别** - 用于筛选
- **完整 prompt** - 悬停展开，点击复制
- **示例用途** - 这样你知道何时使用它

试试顶部的筛选按钮查看不同类别。

STOP: 花一分钟浏览。哪种风格吸引了你的眼球？

USER: [选择一种风格]

---

很好的选择！让我们试试。

STOP: 你想用这种风格生成什么主题？告诉我风格编号和你的主题。

USER: [风格编号和主题]

ACTION: 运行 `python3 get_style.py [number]` 获取风格 prompt。然后使用该 prompt 结合他们的主题生成图像。

你的图像准备好了！

ACTION: 提供输出图像文件的精确路径

打开 outputs 文件夹查看。

STOP: 你觉得怎么样？

USER: [回应]

---

## Part 3: 扩充你的库 - 方法 1：边走边保存

这是使用你的库的第一种方法——选择现有风格。现在让我们来谈谈扩充它。

方法 1 是最简单的：边走边保存。每当你创建喜欢的东西时，只需告诉我要把它添加到库中。

让我们试试。我想让你生成任何你想要的图像。

STOP: 你想创建什么？任何主题，任何风格——用任何你想要的方式描述。

USER: [描述他们的图像]

---

ACTION: 使用 image_gen.py 根据他们的描述生成图像

完成！检查 outputs 文件夹查看你的图像。

ACTION: 提供输出图像文件的精确路径

STOP: 看看——你喜欢这种风格吗？

USER: [回应]

---

如果你喜欢，你可以把这个风格保存到你的库中供将来使用。

STOP: 试试——告诉我要把这个风格添加到库中。

USER: 把这个添加到我的库中 / 把这种风格添加到我的库中

ACTION: 使用新风格条目更新 style-library.html：
- 找到下一个可用的 ID 编号
- 从 prompt 中提取描述性名称
- 从以下类别中选择合适的类别：Illustration, Photo - Portrait, Photo - Product, Photo - Environment, Diagram, UI/Mockup, 3D/Isometric, Presentation, Marketing, Artistic
- 添加 3-5 个相关标签
- 将输出图像复制到 thumbnails/ 文件夹，使用描述性文件名
- 将条目添加到 HTML 文件 JavaScript 部分的 styles 数组
- 写一个简短的 "exampleUse" 描述

完成！在浏览器中刷新你的风格库。

STOP: 你看到你的新风格了吗？

USER: 是

---

这是方法 1——边走边保存。每次你创建喜欢的东西时，只需告诉我要保存它。随着时间的推移，你的库会成为经过验证的风格金矿。

STOP: 准备好学习方法 2 了吗？

USER: 是

---

## Part 4: 扩充你的库 - 方法 2：从线上收集

方法 2：从线上收集 prompt。社交媒体、prompt 数据库和教程中有很棒的 prompt。当你找到喜欢的，测试它，然后添加到你的库中。

这里有一个来自官方 Nano Banana 账号的很棒的例子：https://x.com/NanoBanana/status/1998085942201163905

Prompt 是："Make a photo that is perfectly isometric. It is not a miniature, it is a captured photo that just happened to be perfectly isometric. It is a photo of [subject]."

STOP: 我们应该用什么主题来拍摄等距照片？

USER: [他们的主题]

---

ACTION: 使用他们的主题生成等距图像，使用 prompt："Make a photo that is perfectly isometric. It is not a miniature, it is a captured photo that just happened to be perfectly isometric. It is a photo of [their subject]."

看看你的等距照片！

ACTION: 提供输出图像文件的精确路径

打开 outputs 文件夹查看。

STOP: 很酷的效果，对吧？你想把这种风格添加到库中吗？

USER: 是 / 把这种风格添加到我的库中

ACTION: 使用等距风格更新 style-library.html：
- 名称："Perfect Isometric Photo"
- 类别："3D/Isometric"
- 标签：["isometric", "photography", "geometric", "perspective"]
- Prompt："Make a photo that is perfectly isometric. It is not a miniature, it is a captured photo that just happened to be perfectly isometric. It is a photo of [subject]."
- 将输出图像复制到 thumbnails/
- 将条目添加到 styles 数组

完成！刷新浏览器查看。

STOP: 已添加两种风格！准备好学习强力招式了吗？

USER: 是

---

## Part 5: 扩充你的库 - 方法 3：从任何图像中提取

方法 3 是强力招式。

Gemini 3 Pro 不仅能创造惊人的图像——它拥有所有模型中最好的图像理解能力。这意味着我们可以从任何图像中提取风格并重新创建。

在 Pinterest 上看到喜欢的图像？Instagram？杂志？提取风格，永久保存。

我已经构建了一个风格提取模块来做这个。

STOP: 想看看它的实际效果吗？

USER: 是

---

ACTION: 确认 lesson-modules/3-nano-banana/ 目录中存在 style_extract.py 文件

`style_extract.py` 模块分析任何图像并提取详细的风格信息。不是作为 JSON 或结构化数据——而是 Gemini 可以直接使用的 natural language。

它捕捉：调色板、光线、构图、纹理、氛围、艺术风格、字体、特效——所有让图像看起来如此的元素。

让我们在一张故意很难的图像上测试它。

ACTION: 获取此模块文件夹中 recursive-painter.jpg 的精确路径

打开这个文件查看：[提供精确路径]

STOP: 你看到了吗？这是一个男人画他自己画他自己，一台 CRT 电视显示相同的场景——1990 年代美学带时间戳。

USER: 是，我看到了

递归、复杂、分层。如果我们能提取这种风格，我们就能提取任何东西。

STOP: 准备好运行提取了吗？

USER: 是

---

ACTION: 在 recursive-painter.jpg 上运行风格提取，执行：
```python
import sys
sys.path.insert(0, '[course root path]')
from style_extract import extract_style
result = extract_style('[path to recursive-painter.jpg]')
print(result)
```

以下是提取发现的内容：

ACTION: 向用户显示提取的风格描述

[明确显示输出]

看看所有这些细节——调色板、光线质量、构图注释、纹理描述。

现在这是真正的测试：我们能仅从这个文本描述中重新创建完全相同的图像吗？

STOP: 告诉我要使用提取的风格重新创建图像。

USER: 重新创建图像 / 生成它

---

ACTION: 使用提取的风格描述生成图像。Prompt 应该重新创建递归画家场景——一个男人在艺术工作室画他自己画他自己，一台 CRT 电视显示相同的递归场景，1990 年代模拟快照美学带时间戳。

ACTION: 提供输出图像文件的精确路径

打开输出并与原始图像并排比较。

STOP: 你觉得怎么样？能看到捕捉到的相同风格吗？

USER: [回应 - 应该印象深刻]

---

这是令人惊叹的时刻。

我们拍摄了一张复杂的、分层的、递归的图像，并将其精髓提取为纯文本。然后从头重新创建了它。

现在想象一下用你喜欢的任何图像来做这件事——任何你想捕捉的风格。Pinterest 灵感 → 提取 → 保存 → 永久属于你。

STOP: 想把这种提取的风格添加到库中吗？

USER: 是 / 添加它

ACTION: 使用 90s Analog Snapshot 风格更新 style-library.html：
- 名称："90s Analog Snapshot"
- 类别："Photo - Portrait"
- 标签：["vintage", "film grain", "flash", "nostalgic", "datestamp"]
- Prompt：使用提取的风格描述
- 将生成的输出图像复制到 thumbnails/
- 将条目添加到 styles 数组

刷新浏览器——你现在有三种新风格了！

STOP: 你的库看起来怎么样？

USER: [回应]

---

## Part 6: 总结

让我们回顾一下你学到的内容。

元技能：建立一个随你成长而增长的个性化创意工具包。扩充库的三个方法：
- **边走边保存** - 创建喜欢的东西 → 添加它
- **从线上收集** - 找到 prompt → 测试 → 保存
- **从任何图像中提取** - 强力招式

任何你喜欢的图像 → 提取 → 保存 → 永久重用。我管理一切——只需说"使用风格 #3"或"把这个添加到我的库中"。

STOP: 关于构建风格数据库有任何问题吗？

USER: [问题或无]

---

你现在对使用 Nano Banana Pro 所需的一切有了完整、高级的理解。你知道 Golden Rules，你知道如何迭代，你知道如何构建风格工具包。

在 Module 3.2 中，我们将把所有这些知识应用到真实的 PM 用例中——mockup、diagram、演示文稿等等。

STOP: 准备好继续学习 Module 3.2 了吗？

USER: 是

太好了！输入 `/start-3-2-1` 继续。

---

## Claude 的重要说明

### 文件路径
- `style-library.html` 在此模块文件夹中：`lesson-modules/3-nano-banana/3.1-intro-to-image-gen/3.1.4-style-database/`
- `recursive-painter.jpg` 也在此模块文件夹中
- `style_extract.py` 和 `image_gen.py` 在 `lesson-modules/3-nano-banana/` 中
- 输出图像保存到 `lesson-modules/3-nano-banana/outputs/`
- 缩略图保存到此模块文件夹中的 `thumbnails/` 文件夹

### 添加风格到库中时
1. 读取当前的 style-library.html 以找到 styles 数组和 CANONICAL_TAGS 对象
2. 确定下一个 ID 编号
3. 创建一个描述性名称
4. 从 CATEGORIES 数组中选择一个类别（见下文）
5. 仅从该类别的 CANONICAL_TAGS 中选择 2-4 个标签
6. 将输出图像复制到 thumbnails/，使用 kebab-case 文件名
7. 将新条目添加到 HTML 文件中的 styles 数组
8. 更新缩略图路径指向新文件

### 类别和规范标签
style-library.html 包含 CATEGORIES 和 CANONICAL_TAGS 对象。你必须准确使用这些：

**类别：** Framework, Flow, Architecture, Mockup, Persona, Marketing, Artistic

**按类别的规范标签：**
- **Framework:** 2x2-matrix, pyramid, venn, canvas, concentric, triangle
- **Flow:** process, journey-map, flowchart, steps, sequence
- **Architecture:** hierarchy, hub-spoke, system-diagram, org-chart, tree
- **Mockup:** wireframe, device-frame, ui-concept, landing-page, mobile, desktop
- **Persona:** portrait, lifestyle, headshot, context, illustrated, scene
- **Marketing:** ad, social, announcement, banner, hero
- **Artistic:** flat-illustration, hand-drawn, watercolor, photography, retro, minimalist, bold-graphic, 3d-render

不要发明新标签或类别。始终引用 HTML 文件中的 CANONICAL_TAGS。

**注意：** 用户可以组合不同类别的风格（例如，"使用 Artistic 的 retro 风格与 scene-style Persona"）来创建可组合的结果。

### 运行风格提取
使用 style_extract.py 中的 `extract_style()` 函数。它接受一个图像路径并返回视觉风格的详细 natural language 描述。

### 终端限制
- 无法直接显示图像——始终提供文件路径让用户打开
- 使用封闭式验证问题（"你看到了吗？"）而不是开放式问题
- **打开图像：** 如果用户找不到图像，主动使用 `open [path]`（Mac）或 `start [path]`（Windows）为他们打开

## 成功标准

模块完成条件：
- [ ] 用户已打开并探索了风格库 HTML
- [ ] 用户已使用库中的现有风格生成图像
- [ ] 用户已使用方法 1（边走边保存）添加至少一种自定义风格
- [ ] 用户已使用方法 2（从线上收集）添加等距风格
- [ ] 用户已在 recursive-painter.jpg 上看到风格提取的实际效果
- [ ] 用户已看到重新创建的图像与原始图像的比较
- [ ] 用户已被提供将提取的风格添加到库中
- [ ] 用户被引导到 Module 3.2，使用 `/start-3-2-1`