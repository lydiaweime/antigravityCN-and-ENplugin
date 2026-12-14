---
name: antigravity-zh-guide
description: English-to-Simplified-Chinese UI dictionary, settings reference, slash commands guide, and workflow walkthrough for Antigravity Desktop (2.0) and Antigravity IDE. Activate this skill whenever the user asks what an English button, menu, setting, panel, permission, or shortcut in Antigravity means, or how to operate Antigravity in Chinese/bilingual format.
---

# Antigravity UI English–Chinese Bilingual Reference (软件界面中英对照速查)

Use this glossary and reference whenever helping the user navigate or configure Antigravity so every English label in the UI is paired accurately with its Chinese meaning and usage explanation. Always respond in **sentence-by-sentence English-Chinese format** (never two-column tables).

## 1. Left-Hand Sidebar (左侧主导航栏 — Antigravity 2.0)

- **New Conversation（新建对话）**: Start a fresh chat session with the agent.
- **Projects（项目 / 工作区）**: Open, manage, and switch between local folders or code repositories.
- **Scheduled Tasks（定时任务）**: Create, monitor, and manage recurring background automations (cron) or one-time timers.
- **Skills & Customizations（技能与自定义）**: View, enable, disable, or install Plugins（插件）, Skills（技能）, Rules（规则）, and MCP Servers（MCP 服务）.
- **Settings（设置）**: Configure model selection, security policies, sandbox options, permissions, and appearance.

## 2. Chat Canvas & Input Controls (聊天主画布与输入区)

- **Slash Commands（`/` 斜杠命令）**: Type `/` in the chat box to trigger built-in workflows:
  - `/goal` — **Long-running thorough goal mode（深度目标模式）**: Runs complex or long tasks thoroughly until the goal is completely achieved.
  - `/plan` — **Step-by-step planning（分步规划模式）**: Drafts a structured execution plan for review before making changes.
  - `/grill-me` — **Interactive plan interview（交互式需求对齐）**: Interviews you with clarifying questions to lock down design details.
  - `/browser` — **Built-in browser automation（内置浏览器代理）**: Opens and interacts with live websites and web apps.
  - `/schedule` — **Recurring task or timer（定时与周期任务）**: Sets up scheduled tasks or reminders.
  - `/teamwork` — **Multi-agent teamwork（多智能体协作）**: Coordinates a team of autonomous agents on larger projects.
  - `/boost` — **Deep thinking & verification（增强深度思考模式）**: Uses multi-perspective analysis and rigorous verification for hard problems.
  - `/compact` — **Compact context（上下文压缩）**: Summarizes long chat history to free up context window space.
  - `/learn` — **Persist learned preference（记忆经验与偏好）**: Saves a correction or setup pattern so the agent remembers it next time.
- **`@` Mentions（`@` 引用菜单）**: Type `@` to attach Files/Folders（文件与文件夹）, Previous Conversations（历史对话）, Terminal Sessions（终端会话）, Rules（规则）, or MCP Tools（MCP 工具） as context.
- **Media Uploads（媒体与文件上传）**: Drag-and-drop or paste screenshots, images, PDFs, or files directly into the chat input.

## 3. Auxiliary Pane (右侧辅助面板)

- **Subagents（子智能体）**: Inspect parallel subagents (such as Browser or Research agents) launched by the main agent.
- **Background Tasks（后台任务）**: Monitor running commands, dev servers, or timers.
- **Artifacts（成品文档 / 产物）**: View structured markdown reports, plans, diagrams, or interactive widgets created during the conversation.
- **Files Changed（已更改文件）**: Review diffs of files created or edited by the agent.
- **Terminals（终端）**: View shell sessions and command outputs.

## 4. Settings & Permissions (设置与权限面板)

### Global Settings (全局设置)
- **Model Selection（模型选择）**: Switch the active AI model (e.g., Gemini Flash for speed, Gemini Pro / Carbon for deeper reasoning).
- **Tool Execution Policy（工具执行审批策略）**: Controls whether terminal commands require manual confirmation:
  - `always-proceed`（始终自动执行）: Runs commands without asking each time.
  - `request-review`（请求审核确认）: Asks for your approval before running potentially impactful commands.
  - `strict`（严格审核模式）: Requires explicit confirmation for every command.
  - `proceed-in-sandbox`（沙盒内自动执行）: Automatically runs commands inside the isolated sandbox, asking before leaving sandbox boundaries.
- **Terminal Sandbox（终端安全沙盒）**: Isolates shell commands in a restricted environment to protect your system.
- **Non-Workspace File Access（工作区外文件访问权限）**: `allow`（允许）/ `ask`（每次询问）/ `deny`（拒绝） reading or writing files outside the active project folder.
- **Internet Access Policy（网络访问策略）**: `allow`（允许）/ `ask`（每次询问）/ `deny`（拒绝） outbound network requests.
- **Permission Grants（已授权权限列表）**: Manage saved allow/deny rules for specific paths, commands, and URLs.
- **Command Allowlist / Denylist（命令白名单 / 黑名单）**: Commands that are always permitted or always blocked.
- **Browser Allowlist（浏览器域名白名单）**: Domains the browser subagent is permitted to visit.
- **Notifications（系统通知）**: Show desktop notifications when a task finishes or needs your input.
- **Appearance（外观显示）**: Switch Light / Dark / System theme（浅色/深色/跟随系统主题） and adjust conversation width（对话宽度）.
- **App Settings（应用运行设置）**: Keep computer awake（保持电脑唤醒）, Run in background（后台驻留运行）, Auto-check for updates（自动检查更新）.

### Project-Level Settings (项目级覆盖设置)
Overrides global defaults for the currently active project only:
- **File Access Policy（文件访问策略）**, **Internet Access Policy（网络策略）**, **Sandbox Mode（沙盒模式）**, **Auto-Execution Policy（自动执行策略）**, and **Permission Grants（项目权限授权）**.

## 5. Antigravity IDE Features (编辑器版专属界面与快捷键)

- **Antigravity Tab / Autocomplete & Supercomplete（智能补全与超级补全）**: Press `Tab` to accept code predictions, multi-line diffs, `Tab to Jump`（跳转下一编辑点）, or `Tab to Import`（自动补充导入）; press `Esc` to dismiss.
- **Inline Command（行内指令 — `Ctrl+I` / `Cmd+I`）**: Select code (or place cursor) and press `Ctrl+I` to edit, refactor, explain, or add bilingual comments in place.
- **Sidebar Chat & Agent Mode（侧栏对话与智能体模式）**: Full multi-step coding agent inside the IDE sidebar, including **Planning Mode（规划模式）**.
- **Inline Code Lenses（代码上方快捷按钮）**: One-click actions above functions/classes (`Refactor` 重构, `Write Tests` 写测试, `Explain Code` 解释代码).
- **Visual Diff Overlays（可视化红绿差异对比）**: Accept (`Accept`) or Reject (`Reject`) proposed code edits directly in the editor.
- **Diagnostic Auto-Fix（报错自动修复）**: Trigger the agent directly from red squiggly errors or the `Problems`（问题） pane.
