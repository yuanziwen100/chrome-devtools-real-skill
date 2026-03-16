# Chrome DevTools Real Skill

用于让 Codex 连接并操作用户现有 Chrome profile 的技能仓库。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/yuanziwen100/chrome-devtools-real-skill?style=flat-square)](https://github.com/yuanziwen100/chrome-devtools-real-skill/stargazers)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-0F172A?style=flat-square)](./skill/SKILL.md)
[![MCP Tool](https://img.shields.io/badge/MCP-chrome--devtools--real-2563EB?style=flat-square)](./skill/agents/openai.yaml)

[English](./README.md) | 中文

## 双语简介

`chrome-devtools-real` is a Codex skill for working inside the user's real Chrome session.

`chrome-devtools-real` 是一个让 Codex 直接接入用户真实 Chrome 会话的技能。

It is useful when the task depends on login state, extensions, existing tabs, or the user's normal browsing profile.

当任务依赖登录态、浏览器扩展、现有标签页或用户平时使用的浏览器 profile 时，这个技能更合适。

## 概览

这个 skill 为真实浏览器场景提供了一套更可靠的工作方式：

- 连接用户已经打开的 Chrome 标签页，而不是新开一个隔离自动化浏览器
- 复用现有登录态、扩展状态和浏览器上下文
- 动作前先检查页面，动作后做显式校验
- 多标签任务结束后额外确认最终焦点标签页

## 仓库结构

```text
.
|-- README.md
|-- README-ZN.md
|-- .gitignore
|-- LICENSE
`-- skill/
    |-- SKILL.md
    |-- agents/
    |   `-- openai.yaml
    `-- references/
        `-- real-chrome-workflow.md
```

## 安装方式

1. 克隆或下载本仓库。
2. 将 `skill/` 目录复制到 Codex 的技能目录。
3. 如有需要，将复制后的目录命名为 `chrome-devtools-real`。

典型目标路径：

```text
~/.codex/skills/chrome-devtools-real
```

当前这台机器上的对应路径：

```text
C:\Users\15790\.codex\skills\chrome-devtools-real
```

## 推荐用法

1. 启动带有 `chrome-devtools-real` MCP 工具的 Codex。
2. 让目标 Chrome 窗口保持打开，并确保使用的是你真正想复用的 profile。
3. 当任务依赖真实浏览器状态时，显式调用这个 skill。

示例提示词：

```text
Use $chrome-devtools-real to inspect and control my existing Chrome window.
```

## 相关技能

如果你需要在这个真实浏览器传输层之上进一步结合 PageAgent，可查看 [page-agent-browser-skill](https://github.com/yuanziwen100/page-agent-browser-skill)。

## 许可证

本仓库基于 [MIT License](./LICENSE) 发布。
