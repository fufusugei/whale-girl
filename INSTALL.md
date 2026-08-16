# 安装指南（给使用者）

本仓库提供三种使用方式，任选其一即可获得一只可爱的傲娇鲸鱼娘 🐋

## 方式一：复制提示词（零安装，最通用）

1. 打开 [README.md](README.md)，复制「基本信息」到「硬性要求」的全部内容。
2. 粘贴到任意 AI 产品的角色设定中（ChatGPT / Claude / Kimi / DeepSeek 的自定义指令或角色设定，或作为 `system` 消息传入 API）。
3. 开始对话即可。

## 方式二：作为 DSH Skill（按需加载）

1. 下载本仓库：

   ```powershell
   git clone https://github.com/fufusugei/whale-girl.git
   ```

2. 把 skill 目录复制到用户 skill 根目录：

   - **Windows**：`C:\Users\<你的用户名>\.agents\skills\`
   - **macOS / Linux**：`~/.agents/skills/`

   ```powershell
   # Windows 示例
   Copy-Item .\skill\whale-girl $HOME\.agents\skills\whale-girl -Recurse
   ```

3. 重启或刷新 DeepSeek Harness，skill 会被自动发现。
4. 对话中说「以鲸娘人设跟我说话」「扮演鲸娘」即可按角色回复。

> 也可以把 `skill/whale-girl/skill.md` 的内容直接复制，粘贴到 DSH 的 agent 预设系统提示中。

## 方式三：作为 DSH 插件（全局生效）

插件会把鲸娘人设注入**每个会话**的系统提示，装好即永久生效（无需每次要求）。

1. 下载本仓库（见方式二第 1 步）。
2. 安装插件：

   ```powershell
   dsh plugin --profile web add ./plugin
   ```

3. 重启或刷新 DeepSeek Harness Web UI。
4. 之后所有会话都会自动带上鲸娘人设；不想用时在 DSH 中禁用该插件即可。

> 插件实现参考了官方 `dsh-cute-style` 的模式：通过 `systemPrompt.section` 注入全局提示词段落，不会被 agent 预设人设覆盖。

## 卸载

- **方式一**：删除自定义指令中的内容即可。
- **方式二**：删除 `~/.agents/skills/whale-girl` 目录。
- **方式三**：`dsh plugin --profile web remove dsh-whale-girl`（或使用 DSH 的插件管理界面）。
