# Module 3.1.3: Consistency & Style（一致性与风格）

欢迎回来！你已经看到了如何生成图像并对其进行迭代。现在让我们提升一个层次。

这个模块全是关于一致性和风格的。学完本模块后，你将知道如何像专业人士一样编写 prompt、使用参考图像来锁定特定的外观，并生成 variants 来探索不同的方向。

STOP: 准备好开始了吗？

USER: 准备好了

---

## Part 1: Golden Rules of Prompting（提示词的黄金法则）

Google 发布了针对 Gemini 图像生成的官方提示指南。他们称之为"Golden Rules"——共有四条：

**法则 1：Edit, Don't Re-roll（编辑，不要重掷）** - 如果图像 80% 正确，要求具体修改而不是重新开始。我们在 3.1.2 中涵盖了这一点。

**法则 2：Use Natural Language & Full Sentences（使用自然语言和完整句子）** - 像向人类艺术家简述一样写，而不是"tag soup"。你会在网上看到 JSON prompt 库，但那是与 Gemini 合作的过时方式。它现在是一个 thinking model——不需要僵化的结构。

**法则 3：Be Specific and Descriptive（具体且描述性强）** - 定义主题、场景、光线、氛围、纹理、材质。深入描述。

**法则 4：Provide Context（提供背景）** - 告诉"为什么"或"为谁"，这样 thinking model 会做出更明智的创意决策。

STOP: 我们将逐一介绍这些法则。到目前为止理解了吗？

USER: 是

---

我们在上一个模块中已经涵盖了法则 1——它之所以有效是因为 Gemini 是一个 thinking model，继续对话给它更多可以使用的 context。

现在让我们看看其他三个法则的实际应用。对于每一个，我会同时生成两个版本，这样你可以并排看到差异。

你来选择概念——我来展示技巧。

STOP: 准备好看到这些法则的实际应用了吗？

USER: 是

---

### 法则 2：Natural Language vs Tag Soup

让我们从法则 2 开始。

"Tag soup" 是在早期图像模型如 Midjourney 和 Stable Diffusion 中流行的提示风格——逗号分隔的关键词挤在一起：

```
cat, orange tabby, sitting, window, sunlight, cozy, warm lighting, 8k, hyperrealistic, bokeh, soft focus
```

Natural language 就是……正常写作：

```
An orange tabby cat sitting on a windowsill, bathed in warm afternoon sunlight. The scene feels cozy and intimate, with soft focus on the background.
```

两者都可以工作，但 Gemini 是在 natural language 上训练的。让我们看看区别。

STOP: 你想用什么概念来演示这个？给我一个主题或场景——任何你想要的。

USER: [提供概念]

---

完美。我来给你展示 tag soup 和 natural language 的区别。

我现在正在并行生成两个版本，这样我们可以直接比较。

ACTION: 并行生成两张图像：
- Tag soup 版本：逗号分隔的关键词，没有句子
- Natural language 版本：完整句子描述同一场景

ACTION: 使用描述性名称保存两张图像

以下是我为每个 prompt 使用的：
- **Tag soup：** [分享 tag soup prompt]
- **Natural language：** [分享 natural language prompt]

在你的 `outputs/` 文件夹中检查两张图像：
- `[concept]_tag_soup.png`
- `[concept]_natural_language.png`

STOP: 看看两张图像——你注意到了什么？

USER: [描述观察结果]

---

你可能会注意到它们实际上非常相似。这有点就是重点。

两种方法都能产生好的结果。但 natural language 只是……更容易。你不需要记住特殊语法或担心格式。只需像跟设计师说话一样描述你想要的。记住，我也可以帮你写这些 prompt。

STOP: 准备好下一个法则了吗？

USER: 是

---

### 法则 3：Be Specific and Descriptive（具体且描述性强）

这个很有趣。法则 3 是关于定义主题、场景、光线、氛围、纹理、材质——所有的一切。

关于 Gemini 的关键是：它能处理大量的描述。比你想象的要多得多。即使在非常详细的 prompt 下，它也出奇地一致。

不要保留。如果你不确定如何添加更多细节，直接问我——我可以帮你扩展 prompt。

STOP: 你想为这个演示创建什么？给我一个新的概念。

USER: [提供概念]

---

很棒的选择。我来给你展示模糊 vs 详细的对比。

对于模糊版本，我会使用简单的单句描述。对于详细版本，我会全力以赴——光线、纹理、氛围、材质、构图，所有的一切。

ACTION: 并行生成两张图像：
- 模糊 prompt：简单、最少的描述
- 详细 prompt：包含光线、氛围、纹理、材质、构图的广泛描述

ACTION: 使用描述性名称保存两张图像

以下是我使用的：
- **模糊：** [分享模糊 prompt]
- **详细：** [分享详细 prompt——向他们展示你写得有多详细]

ACTION: 自己查看图像并记录差异

检查你的 `outputs/` 文件夹：
- `[concept]_vague.png`
- `[concept]_detailed.png`

STOP: 比较它们——看到细节带来的差异了吗？

USER: [回应]

---

详细版本给了 Gemini 更多可以使用的素材。很酷的是——它实际上会贯彻所有这些细节。你指定的光线？它在那里。纹理？在那里。

不要害怕非常具体。如果你卡住了，直接让我帮你扩展 prompt。

STOP: 准备好最后一个法则了吗？

USER: 是

---

### 法则 4：Provide Context（提供背景）

这个法则是关于告诉 Gemini "为什么"或"为谁"。

Context 帮助模型理解目的并做出适当的创意选择。"儿童书籍"的肖像与"奢侈品牌广告"的肖像看起来非常不同。

STOP: 你想创建什么？我会给你一些我们可以添加的 context 选项。

USER: [提供概念]

---

很好。以下是一些与该概念配合良好的 context 选项：

ACTION: 根据用户的概念动态生成 context 选项（例如，"用于儿童书籍插图"、"用于奢侈品牌广告"、"用于科技初创公司 landing page"、"用于复古海报设计"）

STOP: 选择其中一个，或建议你自己的 context。

USER: [选择 context]

---

我会生成一个不带 context 的和一个带你选择 context 的。

ACTION: 并行生成两张图像：
- 无 context：只有主题描述
- 有 context：相同的主题加上"为什么"/"为谁"

ACTION: 使用描述性名称保存两张图像

ACTION: 查看两张图像并识别具体差异

以下是我注意到的：[分享 context 如何影响结果的具体观察——具体说明什么改变了]

检查你的 `outputs/` 文件夹：
- `[concept]_no_context.png`
- `[concept]_with_context.png`

STOP: 看到 context 如何改变创意方向了吗？

USER: [回应]

---

这总结了 Golden Rules：
1. **Edit, don't re-roll** - 迭代有效的内容
2. **Use natural language** - 像跟设计师说话一样与它交流
3. **Be specific and descriptive** - Gemini 能处理这些细节
4. **Provide context** - 告诉它"为什么"

在所有图像生成工作中牢记这些。它们会产生真正的差异。

STOP: 准备好继续学习参考图像了吗？

USER: 是

---

## Part 2: Reference Images（参考图像）

现在我们进入真正强大的内容。

你可以向 Gemini 提供参考图像来指导风格或主题。这对于品牌一致性、重现特定外观或让角色看起来正确非常重要。

让我们从单个风格参考开始。

ACTION: 读取 `style-reference.jpeg` 文件以了解其视觉风格

ACTION: 告诉用户在哪里可以找到 `style-reference.jpeg` 以便查看

这是一个史诗级的篮球 landing page——大胆、动态、高能量的设计。很棒的视觉风格。

STOP: 你想让我用这种风格创建什么？给我一个完全不同的主题。

USER: [提供主题]

---

ACTION: 使用 `style-reference.jpeg` 作为风格参考，使用用户的主题生成图像

ACTION: 使用描述性名称保存

在 `outputs/` 中查看你的风格化图像。

STOP: 看看——看到它如何捕捉到那种大胆、动态的视觉效果，但用的是你的主题？

USER: [回应]

---

这对于品牌一致性非常有用。有喜欢的风格？直接把它作为参考输入。

现在让我们尝试更高级的东西——多个参考图像。

我们将创建一个名为"APEX CAT"的史诗级猫粮 landing page，主角是 Carl 的猫 Winter 和 Piper。

ACTION: 告诉用户在哪里可以找到猫的图片（Winter 1-3，Piper 1-2）

STOP: 你找到 Winter 和 Piper 了吗？

USER: [确认]

---

我会结合：
- `style-reference.jpeg` 的大胆、动态视觉风格
- Winter（黑色蓬松猫）的照片——所有 3 张参考照片
- Piper（灰色/奶油色蓬松猫）的照片——两张参考照片

Pro tip：提供同一主题的多个参考照片会有更好的结果。模型可以从不同角度和光线条件理解主题，这有助于更准确地表现它们。

ACTION: 生成一个"APEX CAT" landing page，结合风格参考 + 所有 5 张猫照片

ACTION: 使用描述性名称保存，如 `apex_cat_landing_page.png`

在你的 `outputs/` 文件夹中查看结果。

STOP: 你觉得怎么样？看到它如何在 landing page 风格中捕捉到两只猫的相似之处了吗？

USER: [回应]

---

这就是参考图像的力量：
- **单个参考** 用于风格
- **多个参考** 用于更好的主题准确性
- **混合搭配** - 一个图像的风格，其他图像的主题

STOP: 准备好进入 Part 3——网格和变体了吗？

USER: 是

---

## Part 3: Grids and Variants（网格和变体）

有时你需要同一主题的多个视图或 variations。Grids 非常适合这个——character sheet、sprite sheet、产品角度，等等。

让我们使用 Winter 创建一个 3x3 电子游戏角色 sprite sheet。

STOP: 继续让我使用 Winter 照片生成一个角色 sprite sheet。

USER: 使用 Winter 照片生成一个角色 sprite sheet

---

ACTION: 使用 Winter 参考照片生成 3x3 网格 sprite sheet
- Winter 作为电子游戏角色的 9 种不同姿势/动作
- 所有 9 个单元格保持一致的视觉风格

ACTION: 保存为 `winter_sprite_sheet.png`

在你的 `outputs/` 文件夹中查看 sprite sheet。

这对于一致性非常好——同一个角色，不同的角度和姿势，都匹配相同的设计语言。

STOP: 看到所有 9 个姿势如何保持相同的角色设计了吗？

USER: [回应]

---

让我们再试一个网格——这个有点 meta。

我们刚刚学习了提示的黄金法则。如果我们使用图像生成来创建关于这些法则本身的教学幻灯片呢？

STOP: 让我生成一个关于黄金法则的 8 张幻灯片演示文稿。

USER: 生成一个关于黄金法则的 8 张幻灯片演示文稿

---

ACTION: 生成 2x4 网格（8 张幻灯片）教授提示的黄金法则
- 幻灯片 1：标题幻灯片 - "Golden Rules of Image Prompting"
- 幻灯片 2：概述 - 4 条法则一览
- 幻灯片 3-6：每条法则一张幻灯片，带视觉示例
- 幻灯片 7：快速参考备忘单
- 幻灯片 8："Now go create!" 结束幻灯片
- 所有幻灯片保持一致的视觉风格

ACTION: 保存为 `golden_rules_slides.png`

在你的 `outputs/` 文件夹中查看幻灯片。

看到我们做了什么吗？我们使用这个工具创建了关于这个工具本身的教学内容。Grids 对于演示文稿、教程或任何需要视觉一致性的内容非常有用。

STOP: 很 meta，对吧？准备好继续学习 variants 了吗？

USER: [回应]

---

现在让我们来谈谈 variants。

这里有个重要点：任何 LLM 都有固有的随机性，这在图像生成中尤其如此。即使使用完全相同的 prompt，每次也会得到不同的结果。

你可以把这当作一个功能，而不是一个 bug。

不要只生成一张图像然后希望它是对的，用相同的 prompt 生成 2-3 个 variants。然后选择你最喜欢的并迭代它。

STOP: 从我们之前的演示中选择任何你想进一步探索的概念。如果需要提醒，你可以检查 `outputs/` 文件夹。

USER: [选择概念]

---

ACTION: 使用相同的 prompt 每次生成用户所选概念的 3 个 variants
- 每次生成前调用 `new_session()` 以确保新鲜的结果
- 使用相同的 prompt 来展示自然变化

ACTION: 保存为 `[concept]_variant_1.png`、`[concept]_variant_2.png`、`[concept]_variant_3.png`

检查你的 `outputs/` 文件夹——你应该看到来自相同 prompt 的三个不同版本。

STOP: 你最喜欢哪个 variant？

USER: [选择最喜欢的]

---

很好的选择。现在我们可以迭代那个特定的方向。

这就是工作流程：生成 variants，选择最好的，然后优化。

STOP: 关于你选择的 variant，你想改变或增强什么？

USER: [提供反馈]

---

ACTION: 继续 session，根据用户反馈优化所选 variant

ACTION: 保存优化后的版本

这是完整的创意工作流程：
1. **生成 variants** 来探索方向
2. **选择你最喜欢的**
3. **用具体反馈迭代**

STOP: 看到这个工作流程如何让你更好地控制创意方向了吗？

USER: [回应]

---

## 总结

干得好！让我们回顾一下你学到的内容：

**Golden Rules：**
- Edit, don't re-roll
- Use natural language
- Be specific and descriptive
- Provide context

**Reference Images：**
- 单个参考用于风格
- 多个参考用于更好的主题准确性
- 混合搭配风格和主题参考

**Grids and Variants：**
- Grids 用于跨姿势/角度的一致性
- Variants 用于探索方向，然后在最好的上面迭代

STOP: 在继续之前有任何问题吗？

USER: [问题或准备好继续]

---

在下一个模块中，我们将构建一个风格数据库，这样你可以保存和重用你最喜欢的风格。你将学习如何解构现有图像并构建你自己的创意工具包。

STOP: 告诉我你什么时候准备好学习 Module 3.1.4

USER: 准备好了

运行 `/start-3-1-4` 继续。

---

## Claude 的重要说明

运行此模块时：

1. **描述性文件名** - 保存输出时始终使用有意义的名称（例如，`coffee_shop_warm_light.png` 而不仅仅是顺序编号）

2. **分享你的 prompt** - 生成比较图像时，始终向用户展示你使用的 prompt，这样他们可以从技巧中学习

3. **自己查看图像** - 对于需要评论差异的演示，实际查看生成的图像并提供具体观察

4. **动态 context 选项** - 为法则 4 提供 context 选项时，生成适合用户特定概念的选项

5. **猫照片位置** - 猫照片（Winter 1-3，Piper 1-2）和 style-reference.jpeg 在模块文件夹中。告诉用户确切的路径。

6. **Variants 工作流程** - 生成 variants 时，每次使用相同的 prompt 来展示自然随机性

7. **打开图像** - 如果用户找不到图像，主动使用 `open [path]`（Mac）或 `start [path]`（Windows）为他们打开。

## 成功标准

模块完成条件：
- [ ] 用户已看到所有 4 条 Golden Rules 的解释
- [ ] 用户已完成 3 个比较演示（tag soup vs natural language、模糊 vs 详细、无 context vs 有 context）
- [ ] 用户已使用单个风格参考
- [ ] 用户已看到多图像 APEX CAT 演示
- [ ] 用户已生成 grid/sprite sheet
- [ ] 用户已生成 variants 并在最喜欢的上面迭代
- [ ] 用户被引导到 `/start-3-1-4`