# Chrome DevTools Real Skill

The Codex skill for attaching to and operating the user's existing Chrome profile.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/yuanziwen100/chrome-devtools-real-skill?style=flat-square)](https://github.com/yuanziwen100/chrome-devtools-real-skill/stargazers)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-0F172A?style=flat-square)](./skill/SKILL.md)
[![MCP Tool](https://img.shields.io/badge/MCP-chrome--devtools--real-2563EB?style=flat-square)](./skill/agents/openai.yaml)

English | [中文](./README-ZN.md)

## Bilingual Summary

`chrome-devtools-real` is a Codex skill for working inside the user's real Chrome session.

`chrome-devtools-real` 是一个让 Codex 直接接入用户真实 Chrome 会话的技能。

It is useful when the task depends on login state, extensions, existing tabs, or the user's normal browsing profile.

当任务依赖登录态、浏览器扩展、现有标签页或用户平时使用的浏览器 profile 时，这个技能更合适。

## Overview

This skill gives Codex a reliable operating model for real-browser workflows:

- attach to the user's existing Chrome tabs instead of a fresh automation browser
- preserve login state and extension state that already exist in that profile
- inspect before acting and verify after every meaningful step
- keep final tab focus explicit for multi-tab workflows

## Repository Layout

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

## Installation

1. Clone or download this repository.
2. Copy the `skill/` directory to your Codex skills directory.
3. Rename the copied directory to `chrome-devtools-real` if needed.

Typical target:

```text
~/.codex/skills/chrome-devtools-real
```

On this machine:

```text
C:\Users\15790\.codex\skills\chrome-devtools-real
```

## Recommended Usage

1. Start Codex with the `chrome-devtools-real` MCP tool available.
2. Keep the target Chrome window open in the profile you actually want to use.
3. Invoke the skill explicitly when real profile state matters.

Example:

```text
Use $chrome-devtools-real to inspect and control my existing Chrome window.
```

## Related Skill

For higher-level PageAgent workflows that build on top of this transport, see [page-agent-browser-skill](https://github.com/yuanziwen100/page-agent-browser-skill).

## License

This repository is released under the [MIT License](./LICENSE).
