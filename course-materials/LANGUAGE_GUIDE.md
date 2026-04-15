# 语言选择指南 / Language Selection Guide

本课程支持多语言内容。默认语言为英文，但你可以选择使用简体中文学习。

---

## 快速开始 / Quick Start

### 自动语言选择

首次运行课程命令时（如 `/start-1-1`），系统会自动检测语言设置：

1. 如果 `.claude/settings.json` 中的 `language` 字段为空，Claude 会询问你的语言偏好
2. 选择后，设置会自动保存到配置文件中
3. 后续课程将自动使用你选择的语言

### 手动设置语言 / Manual Language Setup

你也可以直接编辑配置文件：

**1. 打开配置文件：**
```
course-materials/.claude/settings.json
```

**2. 修改 `language` 字段：**
```json
{
  "language": "zh",  // "zh" 为中文, "en" 为英文, "" 为空（首次启动将提示选择）
  "version": "1.0.0"
}
```

**3. 保存文件并重启 Claude Code**

---

## 支持的语言 / Supported Languages

| 语言代码 | 语言 | Language |
|---------|------|----------|
| `en` | 英文 (默认) | English (default) |
| `zh` | 简体中文 | Simplified Chinese |

---

## 切换语言 / Switching Languages

要切换语言：

**方法 1：直接编辑配置文件**
1. 打开 `course-materials/.claude/settings.json`
2. 修改 `language` 值为 `"zh"` 或 `"en"`
3. 保存文件
4. 直接运行 `/start-1-1` 等课程命令，将使用新设置的语言

**方法 2：通过对话让 Claude 修改**
在 Claude Code 中直接说：
```
请帮我把课程语言切换为中文
```
或
```
Please switch the course language to English
```

然后直接运行 `/start-1-1` 或其他课程命令即可使用新语言。

---

## 文件结构 / File Structure

课程材料按语言组织：

```
course-materials/
├── .claude/
│   └── settings.json          # 语言配置文件
├── en/                         # 英文内容
│   ├── lesson-modules/
│   ├── company-context/
│   └── course-structure.json
└── zh/                         # 中文内容
    ├── lesson-modules/
    ├── company-context/
    └── course-structure.json
```

---

## 故障排除 / Troubleshooting

### 配置文件不存在

如果 `.claude/settings.json` 文件不存在，Claude Code 会在首次运行时自动创建默认配置文件。

### 切换语言后没有生效

1. **完全退出 Claude Code** (不是最小化，是完全关闭)
2. 重新启动 Claude Code
3. 重新输入课程命令

### 检查当前语言设置

在 Claude Code 中，你可以询问：
```
What language am I using?
```

或中文：
```
我当前使用的是什么语言？
```

Claude 会告诉你当前的语言设置。

---

## 获得帮助 / Getting Help

如果你遇到语言设置问题：

1. 检查配置文件是否存在：`course-materials/.claude/settings.json`
2. 确认 `language` 字段值正确（`"zh"` 或 `"en"`）
3. 确认使用的是 Claude Code 的最新版本
4. 尝试重新启动 Claude Code

---

## 开发者说明 / Developer Note

### 添加新语言

如果要添加新语言（如日语 `ja`）：

1. 创建新的语言文件夹：`course-materials/ja/`
2. 复制 `en/` 的内容到 `ja/` 并翻译
3. 更新 `course-materials/.claude/settings.json` 添加新语言选项
4. 更新所有命令文件中的语言选择提示

### 语言配置格式

```json
{
  "language": "zh",           // 当前语言代码
  "version": "1.0.0",         // 配置文件版本
  "note": "语言设置说明"
}
```

---

**注意：** 课程的核心教学内容已翻译为中文，但某些文件路径、代码示例和技术术语保持英文，以确保与实际的开发环境一致。
