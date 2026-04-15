---
description: "切换课程语言 / Switch Language"
---

**Do this SILENTLY:**

1. Read `.claude/settings.json` to check current language setting

2. If no language is set or user wants to change:
   - Ask user: "请选择你的语言 / Please select your language:"
   - Options: "中文 (Chinese)" or "English"
   
3. Update `.claude/settings.json` with the selected language:
   - For Chinese: `"language": "zh"`
   - For English: `"language": "en"`

4. Tell user: 
   - If Chinese selected: "语言已切换为中文。你现在可以运行 `/start-1-1` 或其他课程命令来开始使用中文学习。"
   - If English selected: "Language switched to English. You can now run `/start-1-1` or other course commands to begin learning in English."

**Note:** This command allows users to switch between Chinese and English versions of the course at any time. The language change takes effect immediately for the next course command.
