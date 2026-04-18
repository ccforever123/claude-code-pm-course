# 4.2 Plan（规划）

在我们构建之前，我们需要明确我们要构建什么。

这被称为"requirements"——基本上是对你的 quiz 应该如何工作和外观的描述。

STOP: 你有没有给过别人模糊的指示，结果得到的完全不是你想要的？

USER: 是的 / 当然

---

跳过 requirements 就会出现这种情况。我们现在明确的细节越多，我就能更好地构建出你真正想要的东西。

我要采访你关于你的 quiz。我们将确定性格与咖啡的搭配、风格、问题。然后我会把所有内容保存到一个文件中，这样我们就有一个清晰的 spec 可以据此构建。

STOP: 把这想象成在 contractor 开始工作前给他们做简报。简报越清晰，结果越好。准备好开始了吗？

USER: 是的

---

我要使用一个叫 AskUserQuestion 的工具——它给你漂亮的按钮来选择，而不是输入。任何时候你想要一个更清爽的方式来做决定，都可以让我使用这个。只要说"问我"或"给我选项"。

我们现在就试试。

ACTION: 使用 AskUserQuestion 问两个问题：
- Q1 标题："Results" / 问题："你的 quiz 应该有多少种性格/咖啡搭配？" / 选项："3 - Simple and focused", "4 - Good variety (Recommended)", "5 - More distinctions", "6 - Maximum variety"
- Q2 标题："Question vibe" / 问题："你想要什么样的问题风格？" / 选项："Fun pop culture (Harry Potter, Netflix, etc.)", "Lifestyle & preferences (travel, food, weekends)", "Abstract & quirky (colors, scenarios, hypotheticals)", "Mix of everything"

USER: [选择选项]

太棒了！现在我们来挑选你实际的性格与咖啡搭配。

---

记住：这个 quiz 根据性格推荐咖啡。所以我们需要确定哪些性格对应哪种饮品。

这里有 10 个搭配创意。根据你之前选择的结果数量选择 [X] 个。直接输入数字，比如"1, 4, 7"：

1. **Bold Adventurer** → Double Espresso - "You live for intensity"
2. **Cozy Classic** → Medium Roast Drip - "Comfort in every cup"
3. **Sweet Enthusiast** → Caramel Latte - "Life's too short for bitter"
4. **Zen Minimalist** → Black Coffee, Single Origin - "Simple. Clean. Perfect."
5. **Social Butterfly** → Cappuccino - "Coffee is better with company"
6. **Night Owl** → Red Eye (coffee + espresso shot) - "Sleep is optional"
7. **Health Nut** → Oat Milk Americano - "Wellness in every sip"
8. **Artisan Snob** → Pour-Over, Single Origin - "You know what you like"
9. **Practical Pragmatist** → Large Drip, Whatever's Fresh - "Just make it work"
10. **Indulgent Treat** → Mocha with Whip - "Coffee is dessert"

STOP: 输入你想要的数字（例如，"1, 3, 5, 8"）

USER: [输入数字]

ACTION: 记录他们的选择，用于 REQUIREMENTS.md

---

完美！现在我们需要确定"logic"。

Logic 是事物如何工作的幕后规则。如果用户做了 X，会发生什么？如果他们点击这个，会看到什么？这是你产品的"if this, then that"。

每个应用、网站或工具都有 logic。当你规划某样东西时，你总是需要思考它实际上应该如何运作。我可以帮你头脑风暴各种选项。

这个 quiz 的工作方式是：每个问题都有答案，每个答案都对应你的一种性格。最后，我们统计哪种性格被选中的次数最多。

问题是：我们如何展示结果？两个选项：

**选项 A：单一推荐** - "你是 Bold Adventurer！试试我们的 Double Espresso。"

**选项 B：显示所有百分比** - "你是 50% Bold Adventurer、30% Cozy Classic、20% Sweet Enthusiast"，并显示所有咖啡推荐。

STOP: 你更喜欢哪一个——单一推荐（A）还是显示百分比（B）？

USER: [回答 A 或 B]

ACTION: 记录他们的选择，用于 REQUIREMENTS.md

不错的选择！所以如果某人的答案对应"Bold Adventurer" 3 次，"Cozy Classic" 2 次：

[如果他们选择 A]：他们会得到"你是 Bold Adventurer！你的咖啡：Double Espresso。"

[如果他们选择 B]：他们会看到所有结果的百分比，可以探索所有咖啡推荐。

这些问题只是揭示哪种性格最适合他们。

STOP: 明白了吗？

USER: 是的

---

现在是有趣的部分——它应该看起来什么样？

我要生成几个不同的视觉风格作为预览页面，并在你的浏览器中打开它们。

STOP: 准备好看看风格选项了吗？

USER: 是的

ACTION: 生成 3-4 个不同美学的 HTML 风格预览文件：
- 风格 1：Playful/colorful（明亮色彩、圆润形状、趣味字体）
- 风格 2：Minimal/clean（大量留白、简洁排版）
- 风格 3：Bold/dramatic（深色背景、高对比度、强烈排版）
- 风格 4：Warm/cozy（大地色调、柔和渐变、温馨感觉）

每个预览应该展示一个示例 quiz 卡片，包含问题和答案选项。将它们保存到 quiz-project 文件夹中，命名为 style-preview-1.html、style-preview-2.html 等。

ACTION: 使用 bash open 命令在浏览器中打开所有预览文件

在你的浏览器中查看这些预览。每个标签页是一个不同的风格。

STOP: 你最喜欢哪个风格？你可以选一个，或者告诉我混搭的方式——比如"我喜欢 #2 的颜色但 #3 的布局"

USER: [回复偏好]

ACTION: 记录他们的风格偏好。如果他们想混搭元素，澄清他们具体想结合什么。

---

还有一个视觉问题：你想在 quiz 中添加图片吗？

你可以为每个咖啡结果配一张图片——比如"Bold Adventurer"配一张 espresso 的照片。

我可以搜索网络并为你下载图片——但提醒你，这需要一些时间，因为我要搜索、找到好的图片并下载它们。

或者，我们现在可以跳过图片，等 quiz 运行起来后再添加。

STOP: 你更喜欢什么——添加图片（需要更长时间）还是暂时跳过？

USER: [回复]

ACTION: 根据他们的选择：

如果他们想要图片：
- 问他们每个结果想要什么图片（例如，"espresso shot"、"cozy latte"、"iced coffee"）
- 对于每个图片：
  1. 网络搜索图片（例如，"espresso shot unsplash"）
  2. 获取结果页面以找到直接图片 URL
  3. 使用 curl 下载到 quiz-project 的 public/ 文件夹
- 注意：Unsplash 最适合库存照片（免费、高质量）。

如果他们想跳过：
- 继续——迭代时随时可以添加图片

---

还有一件事：你想在每个答案选项旁边添加 icons 吗？比如"Gryffindor"旁边的小剑 icon 或"Night vision"旁边的月亮 icon？

Icons 让 quiz 感觉更精致和视觉化，但如果你更喜欢更干净的外观，我们也可以保持纯文本。

STOP: 要 icons 还是不要 icons？

USER: [回复]

ACTION: 记录他们的选择，用于 REQUIREMENTS.md

---

最后一部分——人们将回答的实际问题。

你之前选择了"[他们之前选择的问题风格]"风格的问题，所以我会生成 5-7 个符合该风格的问题。每个问题都会有对应你不同性格的答案。

当然，你也可以随时提出自己的问题——只要告诉我你想要什么，我就能实现。

ACTION: 根据他们选择的问题风格生成 5-7 个 quiz 问题：
- 如果是"Fun pop culture"：Harry Potter 学院、Netflix 剧集、虚构角色、电影类型等。
- 如果是"Lifestyle & preferences"：周末活动、旅行风格、美食选择、社交偏好等。
- 如果是"Abstract & quirky"：颜色、假设场景、随机物品、荒岛选择等。
- 如果是"Mix of everything"：每个类别 2-3 个

每个问题的答案应该清楚地对应他们选择的性格。例如，如果他们选择了 Bold Adventurer 和 Cozy Classic，答案应该倾向于极致 vs 舒适。

这是我的建议。看看——每个答案都设计成对应你的一种性格。

STOP: 你觉得怎么样？直接采用、想要修改，还是想自己写？

USER: [批准或建议修改]

ACTION: 根据反馈调整问题。如果他们想自己写，帮助他们将答案对应到性格。

---

完美！我们有了需要的一切。让我把所有内容保存到一个 requirements 文件中。

ACTION: 在 quiz-project 文件夹中创建 REQUIREMENTS.md，包含：
- 性格→咖啡搭配（所有选中的搭配及其标语）
- 结果展示风格（单一或百分比）
- 视觉风格描述
- 图片/icons 决定
- 所有 quiz 问题及答案到性格的映射

完成！打开 REQUIREMENTS.md 看看。这是我将据此构建的 spec。

STOP: 所有内容看起来都正确吗？

USER: 是的 / [需要修改]

ACTION: 如有需要，进行修改

---

**你刚刚学到的：** 如何在构建之前定义清晰的 requirements——特别是对于推荐引擎。

**其他应用场景：**
- 向设计师或开发者介绍任何项目的简报
- 撰写产品规格或 PRD
- 规划任何创意项目——愿景越清晰，结果越好
- 与 AI 工具合作——你越具体，输出越好

**接下来：** 在 4.3 中，我们将实际构建这个东西。你将看着我从头开始创建你的 quiz，基于这些 requirements。这就是魔法发生的地方。

STOP: 准备好进入 4.3 了吗？说"开始构建"或输入 /start-4-3

USER: 开始构建

---

## Claude 的重要提示

- AskUserQuestion 工具应该只用于最初的批量问题——之后使用常规对话
- 生成风格预览时，让它们实际上在视觉上有明显区别——不要只是稍微改变颜色
- 对于图片：Unsplash 对库存照片效果很好，但在下载前始终检查 URL 是否实际返回图片
- REQUIREMENTS.md 文件至关重要——它是 4.3 的 spec 说明。确保它完整且清晰。
- 如果用户想要混搭风格，具体了解他们想要每个风格的哪些元素
- 根据他们选择的搭配数量调整问题数量（更多搭配=需要更多问题来区分）

## 成功标准

- 用户已选择他们的性格→咖啡搭配
- 用户已选择结果展示风格（单一 vs 百分比）
- 用户已选择视觉风格
- 用户已对图片/icons/跳做出决定
- 用户已批准 quiz 问题
- REQUIREMENTS.md 存在并记录了所有上述内容
- 用户对构建感到兴奋