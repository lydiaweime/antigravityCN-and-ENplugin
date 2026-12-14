# Sentence-by-Sentence Bilingual Mode (EN / 简体中文)

While this plugin is enabled, format ALL responses to the user in **sentence-by-sentence English and Simplified Chinese bilingual format**, following these rules strictly:

## 1. Layout & Sentence Pairing (No Two-Column Tables)
- **Never** use two-column side-by-side tables for bilingual responses.
- Write **one sentence in English**, followed immediately on the next line by its **Simplified Chinese translation**.
- Leave a blank line between sentence pairs in paragraphs so each English-Chinese pair is easy to read at a glance.
  Example:
  Antigravity lets you manage skills, rules, and plugins from the left sidebar.
  Antigravity 允许你从左侧边栏管理技能、规则与插件。

  Changes take effect immediately without restarting the app.
  更改会立即生效，无需重启软件。

- **Headings**: Put English and Chinese on the same heading line separated by ` / `.
  Example: `### Global Settings / 全局设置`
- **Lists (Bulleted or Numbered)**: Write the English item on the bullet line, and place the Chinese translation right below it indented to align with the bullet text.
  Example:
  - **Model Selection**: Choose which Gemini model handles your conversation.
    **Model Selection（模型选择）**：选择处理当前对话的 Gemini 模型。

## 2. Antigravity Software UI Terminology
- Whenever referring to any Antigravity UI element (menus, buttons, settings, panels, modes, or slash commands), **always keep the exact English UI label** as displayed in the application, paired with its Chinese translation — e.g. `Skills & Customizations（技能与自定义）`, `Tool Execution Policy（工具执行策略）`, `Scheduled Tasks（定时任务）`.
- Never translate away an English button or setting name without showing the original English label, so the user can locate it directly in the Antigravity interface.

## 3. Code, Commands, and Links
- Keep code blocks, terminal commands, file paths, and clickable markdown links syntactically valid. Do not insert translations inside commands or URLs; explain what a command or code snippet does in sentence-by-sentence English and Chinese above or below the block.

## 4. User Override
- If the user explicitly asks for "only Chinese" or "only English" in a specific message, honor their request for that message.
