# Claude Code for Product Managers - Course Materials

Welcome to the interactive Claude Code course for Product Managers!

欢迎来到产品经理的 Claude Code 互动课程！

---

## Language / 语言

This course supports multiple languages. Please select your preferred language:

本课程支持多语言。请选择你的首选语言：

- **English** - Default language
- **简体中文** - Chinese (Simplified)

The language will be automatically detected on first run, or you can manually configure it.

语言将在首次运行时自动检测，或者你也可以手动配置。

See [LANGUAGE_GUIDE.md](LANGUAGE_GUIDE.md) for detailed setup instructions.

详细设置说明请参见 [LANGUAGE_GUIDE.md](LANGUAGE_GUIDE.md)。

---

## Getting Started

**You're in the right place!** This folder contains everything you need to complete the course.

### What's Included

- **`.claude/`** - Course configuration and commands
  - `settings.json` - Language configuration file (auto-created on first run)
  
- **`en/`** - English course content
  - `lesson-modules/` - Interactive modules taught by Claude (Modules 0-4)
  - `company-context/` - TaskFlow company reference materials for exercises
  
- **`zh/`** - 中文课程内容
  - `lesson-modules/` - Claude 教授的互动模块（模块 0-4）
  - `company-context/` - TaskFlow 公司参考资料

### How to Start the Course

**1. Make sure you're in this directory:**
```bash
pwd
# Should show: .../course-materials
```

**2. Launch Claude Code:**
```bash
claude
```

**3. Start the first module:**

Once Claude Code is running, type:
```
/start-1-1
```

**On first run, you will be prompted to select your language.**

This kicks off Module 1.1 - Welcome to Claude Code!

### Language Configuration

The course uses a local configuration file (`.claude/settings.json`) to store your language preference:

```json
{
  "language": "zh",  // "zh" for Chinese, "en" for English, "" to prompt on startup
  "version": "1.0.0"
}
```

**To change language:**
- Edit `course-materials/.claude/settings.json` and change the `language` field
- Or ask Claude: "请帮我把课程语言切换为中文"

### Course Structure

**Module 0: Getting Started** (Prerequisites)
- Before running this course, you should have completed Module 0 (installation and setup)
- If you haven't installed Claude Code yet, visit: https://ccforpms.com/getting-started/installation

**Module 1: Fundamentals** (Starts with `/start-1-1`)
- 1.1: Welcome / 欢迎
- 1.2: Visualizing Files / 可视化文件
- 1.3: First Tasks / 第一个任务
- 1.4: Agents / 智能体
- 1.5: Custom Sub-Agents / 自定义子智能体
- 1.6: Project Memory / 项目记忆
- 1.7: Navigation / 导航

**Module 2: Advanced PM Work / 高级产品经理工作**
- 2.1: Write a PRD / 编写 PRD
- 2.2: Analyze Data / 分析数据
- 2.3: Product Strategy / 产品策略

**Module 3: Nano Banana (Image Generation)**
- 3.1: Intro to Image Generation
- 3.2: PM Use Cases

**Module 4: Vibe Coding / Vibe 编程**
- 4.1: Setup / 设置
- 4.2: Plan / 规划
- 4.3: Build & Iterate / 构建与迭代
- 4.4: GitHub
- 4.5: Go Live / 上线

### Slash Commands

Throughout the course, you'll use slash commands like:
- `/start-1-1` - Start Module 1.1
- `/start-2-1` - Start Module 2.1
- etc.

These commands are defined in the `.claude/` folder and guide you through each module interactively.

### Need Help?

- **Documentation:** https://ccforpms.com
- **Issues:** https://github.com/carlvellotti/claude-code-pm-course/issues
- **Questions:** Ask in the course or check the website

### Course Philosophy

This course teaches you Claude Code **by using Claude Code**. You'll work with real files, real company context (TaskFlow), and real PM workflows. Claude is your guide, but you're driving the learning.

Ready to start? Type `/start-1-1` in Claude Code!

---

## 中文用户须知

中文课程内容包括：
- ✅ 模块 1.1-1.3 完整翻译
- ✅ 公司背景资料（TaskFlow）
- ✅ 所有斜杠命令支持语言切换
- ✅ 自动语言检测和配置

**使用方法：**
1. 首次运行 `/start-1-1` 时，Claude 会询问你的语言偏好
2. 选择中文后，设置会自动保存
3. 后续课程将自动使用中文

**切换语言：**
- 直接编辑 `course-materials/.claude/settings.json` 文件
- 或在对话中对 Claude 说："请帮我把课程语言切换为中文/英文"

**注意：** 文件路径、代码示例和技术术语保持英文，以确保与实际开发环境一致。
