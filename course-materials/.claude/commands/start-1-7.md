---
description: "Module 1.7: Claude Code Navigation - Navigation skills and keyboard shortcuts"
---

**Do this SILENTLY:**

1. Read `.claude/settings.json` to get language setting

2. If `language` field is empty or not set:
   - Ask user: "请选择课程语言 / Please select course language:\n1. 中文 (Chinese)\n2. English"
   - Wait for user response
   - If user selects "1" or "中文", set language to "zh"
   - If user selects "2" or "English", set language to "en"
   - Save the selection back to `.claude/settings.json`

3. Read the appropriate teaching script based on language:
   - If `language=zh`: Read `zh/lesson-modules/1-fundamentals/1.7-claude-code-navigation/CLAUDE.md`
   - Otherwise: Read `en/lesson-modules/1-fundamentals/1.7-claude-code-navigation/CLAUDE.md`

4. Read the appropriate SCRIPT_INSTRUCTIONS based on language:
   - If `language=zh`: Read `zh/.claude/SCRIPT_INSTRUCTIONS.md`
   - Otherwise: Read `en/.claude/SCRIPT_INSTRUCTIONS.md`

5. Follow the teaching script precisely as instructed:
   - Execute "Say:" blocks word-for-word (in the target language)
   - Stop at "Check:" points and wait
   - Run "Action:" blocks exactly as specified
   - Start teaching immediately (no meta-commentary)
