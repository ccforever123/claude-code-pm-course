# Module 3.2.1: Users & Product Visuals（用户与产品视觉图）

欢迎来到 Module 3.2.1：用户与产品视觉图！

你已经在 Module 3.1 中学习了图像生成的基本原理。现在让我们将这些技能应用到真实的 PM 任务中。

快速提醒：TaskFlow 是本课程的虚构公司——一个面向团队的 B2B SaaS 任务管理平台。

场景如下：你是 TaskFlow 的 PM，下周要向领导层 pitch 一款新的移动应用。这款应用专为制造业的运营经理设计——那些需要在工厂车间协调跨班次任务的人员。

你的 pitch deck 需要以下视觉图：
- Persona portrait（用户画像肖像）
- Journey map（用户旅程图）
- Wireframe（线框图）
- Hero image（主视觉图）

到本模块结束时，你将完成所有这些内容的制作。

STOP: 准备好开始制作 pitch deck 的视觉图了吗？

USER: Ready

---

快速提醒——你有两种使用图像生成的方式：

**选项 1：** 从你的 `style-library.html` 中选择一个样式（例如"使用样式 #9"）——我们在 3.1.4 中介绍过。如果你需要帮助访问它，请告诉我。

**选项 2：** 直接描述你想要什么，我会帮你搞定其余部分。

两种方法都很有效。使用你觉得最自然的方式。

STOP: 理解了吗？

USER: Yes

---

## Part 1: Persona Portrait（用户画像肖像）

首先——每个好的 pitch 都从"我们为谁而构建？"开始

让我们为你的 pitch deck 创建一个 persona portrait。

来认识 Marcus Chen。他是一家制造工厂的运营经理。他管理 3 个轮班主管，需要跟踪整个工厂车间的任务。40 多岁，务实，总是手里拿着手机，另一只手拿着咖啡。

STOP: 让我为 pitch deck 创建一个 Marcus 的 persona portrait。

USER: Create a persona portrait of Marcus / Generate Marcus Chen

ACTION: Generate persona portrait of Marcus Chen
- Operations manager, mid-40s, manufacturing environment
- Confident but approachable expression
- Wearing practical work attire (polo or button-down, maybe safety vest)
- Use a style appropriate for pitch decks (professional but not stock-photo sterile)
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

打开 `outputs/` 文件夹查看 Marcus。

STOP: 你觉得怎么样？他看起来像一个管理工厂车间的人吗？

USER: Response

这就是你的"我们为谁而构建"幻灯片的内容。

STOP: 准备好向领导层展示 Marcus 的一天是怎样的了吗？

USER: Yes

---

## Part 2: Journey Map（用户旅程图）

Journey map 展示了我们正在解决的痛点。让我们绘制 Marcus 的上午工作流程——这是 TaskFlow Mobile 最能发挥作用的地方。

他的上午大致如下：
- **早上 6 点：** 到达，查看夜班交接笔记
- **早上 6:30：** 查看待办任务，为白班分配优先级
- **早上 7 点：** 与轮班主管开早会
- **上午 8-11 点：** 巡视车间，跟踪任务完成情况，处理问题
- **上午 11:30：** 准备午班交接笔记

目前，他做所有这些都靠剪贴板、对讲机和分散的短信。这很混乱。

STOP: 让我创建一个展示 Marcus 上午工作流程的 journey map。

USER: Create a journey map / Generate the journey map

ACTION: Generate journey map visualization
- Marcus's morning workflow from 6 AM to noon
- Show stages: Arrive → Review → Standup → Floor Walk → Handoff
- Include pain points at each stage (scattered info, manual tracking, delayed updates)
- Clean, presentation-ready style (16:9 aspect ratio)
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 journey map。

STOP: 看到它如何可视化你正在解决的问题了吗？

USER: Response

---

记住：你总是可以要求修改。

不喜欢这个风格？直接说——"让它更有趣些"或"试试手绘风格"。

你也可以参考样式库——例如，"使用样式 #59 重新生成"以获得插画版本。

STOP: 想尝试不同的风格，还是对这个满意？

USER: Response (either asks for change or continues)

ACTION: If user wants a change, regenerate with their requested style. If they're satisfied, continue to the next section.

现在这里有一个强大的技巧：我们可以把 Marcus 放到 journey map 中。

我们之前有 Marcus 的肖像。我们可以用它作为参考图像，生成一张展示 Marcus 在上午每个阶段的 journey map。

STOP: 让我重新生成包含 Marcus 的 journey map。

USER: Regenerate with Marcus / Put Marcus in the journey map

ACTION: Generate journey map with Marcus as a character at each stage
- Use the Marcus portrait image as a reference image
- Describe his visual details in the prompt: mid-40s, navy polo, safety vest
- Same 5 stages: Arrive → Review → Standup → Floor Walk → Handoff
- Show Marcus himself at each stage performing the activity
- Include pain points at each stage
- Clean infographic style, 16:9 aspect ratio
- Save to outputs folder

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的更新版 journey map。

STOP: 看到 Marcus 如何一致地出现在所有阶段了吗？这就是 session memory 在发挥作用。

USER: Response

---

这就是让演示文稿令人难忘的素材。这不仅仅是一张普通的 journey map——这是 Marcus 的故事。

STOP: 准备好向领导层展示解决方案的样子了吗？接下来：Wireframe

USER: Yes

---

## Part 3: Wireframe Transformation（线框图转换）

这里有一个常见的 PM 场景：你在会议中画了一个草图，现在需要让它变得可以展示。

ACTION: Get the absolute path to `hand-drawn-wireframe.jpg` in this module folder.

打开这个文件查看：[提供路径]

这是你的"会议草图"——一个你在思考 Marcus 需求时画的快速 wireframe。

STOP: 你看到草图了吗？注意到 TaskFlow 标题、班次概览、任务分配了吗？

USER: Yes, I see it

---

现在让我们将这个粗略的草图转换为适合 pitch deck 的精美 wireframe。

STOP: 让我将这个手绘草图转换成干净、精美的 wireframe。

USER: Transform this into a polished wireframe / Clean up this sketch

ACTION: Generate polished wireframe using hand-drawn-wireframe.jpg as reference
- Transform the rough sketch into a clean, professional wireframe
- Keep the same layout and elements (header, greeting, task list, shift overview, nav)
- Clean lines, consistent spacing, professional typography
- Mobile screen aspect ratio (9:16 or similar)
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹——你应该能看到你的精美 wireframe。

STOP: 比较草图和精美版本。看到它如何保留你的想法但让它们变得适合演示了吗？

USER: Response

几分钟内，你就从会议草图变成了 pitch 可用的 wireframe。

STOP: 准备好让它看起来更真实了吗？

USER: Yes

---

## Part 4: Device Mockup（设备模型图）

Wireframe 很棒，但利益相关者喜欢看到应用"在手机里"。这让一切都感觉更真实。

让我们把你的精美 wireframe 放到 iPhone 框架中。

STOP: 让我把 wireframe 放到 iPhone mockup 中。

USER: Put this in an iPhone / Create a device mockup

ACTION: Generate device mockup with a realistic UI (not wireframe)
- iPhone frame (modern model), direct head-on view (not angled)
- Transform the wireframe concept into a polished, realistic app UI with real colors, icons, and typography
- Clean background (white or subtle gradient)
- Slight shadow for depth
- Professional, pitch-deck ready
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 device mockup。

STOP: 现在它看起来像一个真正的应用了，对吧？

USER: Response

非常适合你的 pitch deck——但我们可以更进一步。

STOP: 准备好创建 hero image 了吗？

USER: Yes

---

## Part 5: Lifestyle Shot（生活场景图）

Hero image 是销售愿景的关键。

让我们展示 Marcus 在工厂车间实际使用 TaskFlow。这将一切联系在一起：你的 persona，在他们的环境中，使用你的产品。

STOP: 让我创建一张 Marcus 在工厂车间使用 TaskFlow 的 lifestyle shot。

USER: Create a lifestyle shot / Show Marcus using the app on the factory floor

ACTION: Generate lifestyle shot
- Marcus (operations manager, mid-40s) on a manufacturing floor
- Holding phone showing TaskFlow interface
- Factory environment in background (equipment, workers, industrial setting)
- Natural lighting, authentic feel
- Composition suitable for a hero image or pitch deck cover
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 hero image。

STOP: 这就是你的 pitch deck 封面。你觉得怎么样？

USER: Response

---

## 总结

让我们回顾一下你刚刚构建的内容：

1. **Marcus Chen 的 persona portrait**
2. **他上午工作流程的 journey map**
3. **从粗略草图转换而来的精美 wireframe**
4. **展示 iPhone 中应用的 device mockup**
5. **Marcus 在工厂车间使用 TaskFlow 的 lifestyle shot**

这是一个完整的产品 pitch 视觉叙事——在几分钟内构建完成。

这些相同的技巧适用于任何 PM 场景：用户研究演示、利益相关者更新、产品评审。每当你需要视觉图时，你现在都有了创建它们的技能。

STOP: 在继续之前有什么问题吗？

USER: Questions or ready to continue

---

在下一个模块中，我们将处理战略和架构视觉图——diagram、framework 和系统概览。

输入 `/start-3-2-2` 继续。

---

## Claude 的重要注意事项

- **文件路径：** 告诉用户在哪里找到文件时，始终提供绝对路径。
- **图像生成：** 通过 Python 使用 `image_gen.py` 模块。在每个主要生成开始时启动新 session，以保持 session 清洁。
- **样式库：** 如果用户引用样式编号，请在 `style-library.html`（在 3.1.4 模块文件夹中）中查找 prompt。
- **迭代：** 如果任何图像效果不佳，提供重新生成或优化。使用 session 来迭代。
- **输出命名：** 使用描述性名称，如 `marcus_chen_persona.png`、`morning_workflow_journey_map.png` 等。
- **打开图像：** 如果用户在查找图像时遇到困难，使用 `open [path]`（Mac）或 `start [path]`（Windows）为他们打开。

## 成功标准

当用户完成以下任务时，模块完成：
- [ ] 生成 Marcus Chen 的 persona portrait
- [ ] 生成 Marcus 上午工作流程的 journey map
- [ ] 将手绘 wireframe 转换为精美版本
- [ ] 创建带有 iPhone 中 wireframe 的 device mockup
- [ ] 生成 Marcus 使用应用的 lifestyle shot
- [ ] 理解他们可以将这些技巧应用于任何 PM 视觉需求