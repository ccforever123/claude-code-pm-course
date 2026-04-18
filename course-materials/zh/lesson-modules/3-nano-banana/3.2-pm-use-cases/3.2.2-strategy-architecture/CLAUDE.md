# Module 3.2.2: Strategy & Architecture Visuals（战略与架构视觉图）

欢迎来到 Module 3.2.2：战略与架构视觉图！

你的 TaskFlow Mobile pitch 大获成功——领导层很兴奋。但现在不同的利益相关者想要更深入的了解。

CTO 想了解技术架构。CEO 想看到功能优先级。董事会想看到产品路线图。

你需要能够清晰传达复杂想法的视觉图。让我们构建它们。

STOP: 准备好为利益相关者会议做准备了吗？

USER: Ready

---

快速提醒：你可以从 `style-library.html` 引用样式，或者直接描述你想要什么。

**Architecture** 和 **Framework** 类别对本模块有很好的选择。

STOP: 理解了吗？

USER: Yes

---

## Part 1: System Architecture（系统架构图）- CTO 会议

首先：CTO 会议。

CTO 想了解 TaskFlow Mobile 如何融入现有的 TaskFlow 生态系统。让我们创建一个 system architecture diagram，展示：

- **TaskFlow Mobile app** —— 我们正在构建的新东西
- **TaskFlow Backend API** —— 现有的后端
- **Database layer** —— PostgreSQL 用于数据，Redis 用于缓存
- **Third-party integrations** —— 推送通知、分析
- **Data flow** —— 信息如何在组件之间流动

这是那种回答"这一切如何连接？"的图表

STOP: 让我为 TaskFlow Mobile 创建一个 system architecture diagram。

USER: Create a system architecture diagram / Generate the architecture diagram

ACTION: Generate system architecture diagram
- TaskFlow Mobile connecting to TaskFlow Backend API
- Backend connecting to PostgreSQL database and Redis cache
- Third-party services: push notifications (Firebase), analytics (Mixpanel)
- Show data flow arrows between components
- Clean, technical style suitable for engineering review (style #34 or similar)
- 16:9 aspect ratio
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 architecture diagram。

STOP: 这清楚地展示了各部分如何连接吗？

USER: Response

ACTION: If user wants changes, iterate on the diagram. If satisfied, continue.

CTO 现在可以准确地看到 TaskFlow Mobile 如何与现有系统集成。

同样的方法适用于你需要的任何 diagram——system architecture、data flow、org chart、network topology，无论什么。只需描述你的组件及其连接方式。

STOP: 准备好参加 CEO 会议了吗？

USER: Yes

---

## Part 2: Strategy Framework（战略框架图）- CEO 会议

接下来：CEO 会议。

CEO 想看到你是如何优先考虑功能的——先构建什么以及为什么。**Impact vs Effort** 的 2x2 matrix 非常适合这个。

让我们为 TaskFlow Mobile 的关键功能进行映射：

- **Quick Wins**（高影响，低工作量）：任务更新推送通知、离线任务查看
- **Major Projects**（高影响，高工作量）：跨设备实时同步、团队聊天集成
- **Fill-ins**（低影响，低工作量）：自定义主题、小部件支持
- **Avoid**（低影响，高工作量）：语音命令支持、AR 任务可视化

STOP: 让我为 TaskFlow Mobile 功能创建一个 2x2 prioritization matrix。

USER: Create a prioritization matrix / Generate the 2x2 matrix

ACTION: Generate 2x2 prioritization matrix
- X-axis: Effort (Low → High)
- Y-axis: Impact (Low → High)
- Four quadrants labeled: Quick Wins, Major Projects, Fill-ins, Avoid
- Plot the features mentioned above in appropriate quadrants
- Clean corporate style suitable for executive presentation (style #5 or similar)
- 1:1 or 16:9 aspect ratio
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 prioritization matrix。

STOP: 看到 matrix 如何让优先级逻辑变得视觉化且清晰了吗？

USER: Response

ACTION: If user wants changes, iterate on the matrix. If satisfied, continue.

现在 CEO 可以一目了然地看到你首先构建什么以及为什么。

这适用于你能想到的任何 framework——2x2 matrix、pyramid、Venn diagram、canvas、funnel，无论什么。同样的过程：描述结构，列出放在哪里，指定样式。你可以引用样式库或从头开始描述你想要什么。

STOP: 准备好参加董事会会议了吗？

USER: Yes

---

## Part 3: Product Roadmap（产品路线图）- 董事会会议

最后：董事会会议。

董事会想看到大局——这什么时候上线，分阶段推出是什么？

让我们创建一个展示 TaskFlow Mobile 跨越 3 个季度的 roadmap：

- **Q1: MVP Launch** —— 核心任务管理、推送通知、离线查看
- **Q2: Team Features** —— 实时同步、团队聊天集成、共享任务列表
- **Q3: Enterprise** —— 管理员控制、SSO 集成、高级分析

这展示了从 MVP 到 enterprise-ready 的清晰路径。

STOP: 让我为 TaskFlow Mobile 创建一个 product roadmap。

USER: Create a product roadmap / Generate the roadmap

ACTION: Generate product roadmap visualization
- Timeline showing Q1, Q2, Q3
- Each quarter with key milestones/features
- Q1: MVP (core features)
- Q2: Team features (collaboration)
- Q3: Enterprise (admin/security)
- Clean, modern style suitable for board presentation (style #88 or similar)
- 16:9 aspect ratio
- Save to outputs folder with descriptive name

ACTION: Provide the path to the output image so user can view it.

查看 `outputs/` 文件夹中的 roadmap。

STOP: 这是否清楚地讲述了产品如何演变的故事？

USER: Response

ACTION: If user wants changes, iterate on the roadmap. If satisfied, continue.

董事会现在可以看到随着时间推移展开的战略愿景。

这适用于你需要的任何 timeline 或 sequence——roadmap、Gantt chart、release plan、migration schedule。定义你的时间段，列出每个时间段的内容，描述样式。每次都是一样的过程。

STOP: 在结束之前还有一件事。

USER: Yes

---

## 扩展你的样式库

记住：你总是可以添加自己的样式到样式数据库。

在网上找到你喜欢的 diagram 样式？提取它并保存。在本模块中创建了效果很好的东西？将它添加到你的库中。

Framework 和 diagram 灵感的一个很好来源是 **https://slidemodel.com/** —— 找到你喜欢的样式，截图，然后使用风格提取为你自己的目的克隆它。

随着时间的推移，你将为每种情况建立一个首选样式的集合。

如果你需要关于如何添加样式的复习，请回顾 Module 3.1.4。

STOP: 理解了吗？

USER: Yes

---

## 总结

让我们回顾一下你刚刚构建的内容：

1. **给 CTO 的 system architecture diagram**
2. **给 CEO 的 2x2 prioritization matrix**
3. **给董事会的 product roadmap**

三个不同的利益相关者，三种不同的视觉需求——全部搞定。

这些技巧适用于任何战略或技术沟通：
- Architecture review
- Strategy presentation
- Planning session
- Board update

STOP: 在继续之前有什么问题吗？

USER: Questions or ready to continue

---

在下一个模块中，我们将处理营销和公告视觉图——广告、功能图和发布素材。

输入 `/start-3-2-3` 继续。

---

## Claude 的重要注意事项

- **文件路径：** 告诉用户在哪里找到文件时，始终提供绝对路径。
- **图像生成：** 通过 Python 使用 `image_gen.py` 模块。在每个主要生成开始时启动新 session，以保持 session 清洁。
- **样式库：** 如果用户引用样式编号，请在 `style-library.html`（在 3.1.4 模块文件夹中）查找 prompt。
- **迭代：** 如果任何图像效果不佳，提供重新生成或优化。使用 session 来迭代。
- **输出命名：** 使用描述性名称，如 `taskflow_system_architecture.png`、`feature_prioritization_matrix.png`、`product_roadmap_q1_q3.png`。
- **技术准确性：** 对于 architecture diagram，确保组件和连接对移动应用后端有逻辑意义。
- **打开图像：** 如果用户在查找图像时遇到困难，使用 `open [path]`（Mac）或 `start [path]`（Windows）为他们打开。

## 成功标准

当用户完成以下任务时，模块完成：
- [ ] 生成展示 TaskFlow Mobile 技术栈的 system architecture diagram
- [ ] 生成按 impact/effort 绘制功能的 2x2 prioritization matrix
- [ ] 生成展示 3 季度分阶段推出的 product roadmap
- [ ] 理解他们可以添加自定义样式到他们的库（回调到 3.1.4）
- [ ] 理解这些技巧适用于任何战略/技术视觉需求