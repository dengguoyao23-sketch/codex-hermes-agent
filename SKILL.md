---
name: codex-hermes-agent
description: 触发：'用codex干'或自评复杂→提议放行。架构师分诊→spec→委托→双测验收。
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Coding-Agent, Codex, Architect, Delegation]
    related_skills: [codex, grilling]
---

# codex-hermes-agent

Hermes 是架构师，Codex 是施工队。遇到复杂代码任务：架构师设计、委托、验收；Codex 实现。**Codex 的自报完成永远不算数。**

## When to Use

- 用户说"用 codex 干" / "按架构师流程走" / 点名要 Codex
- 代码任务命中复杂判据，架构师提议放行且用户批准
- 简单任务不要走本流程——架构师直接写

## 触发与分诊

接到代码任务先花 30 秒自检判据，并在回复里说明路由原因（可见、可被用户纠正）：

1. **用户点名**："用 codex 干" / "按架构师流程走" → 直接委托，不问理由
2. **架构师自评复杂** → 提议放行："命中复杂判据，建议交 Codex（gpt-5.6-sol），是否放行？" → 用户批准才调。**默认拒绝**
3. **简单任务**（单文件小改、文案/配置调整、机械重复修改）→ 架构师自己干，不劳烦 Codex

复杂判据（命中任一即提议）：
- 体量：预估 >200 行，或涉及 ≥3 个文件
- 陌生领域：不熟的框架/库/API
- 结构性变更：重构、跨模块接口改动、schema 迁移

## 委托前：极简 spec（一屏内，四段）

1. **目标**：一句话
2. **涉及文件**：列表
3. **接口契约 / 关键约束**：签名、边界、禁止事项
4. **验收命令**：架构师指定的测试/构建/验证命令

spec ≤ 一屏 → 内联进 exec prompt；超长 → 落盘成文件再引用路径。

## 委托执行

```
codex exec --sandbox workspace-write '<spec + handoff 指令>'
```

- **`pty=true` 必须**——Codex 是交互式终端程序，无 PTY 会挂
- 长任务 `background=true` + process poll/log 监控，耐心等，别频繁打扰
- **必须在 git 仓库内运行**；非 git 场景先 `git init` 或拒绝
- 模型沿用用户 `~/.codex/config.toml`（gpt-5.6-sol），不覆盖
- `--yolo`（dangerously-bypass）默认禁用；需逐次特批，特批前先说明 Codex 要干嘛
- 调用细节（flags、worktree、PR review 等）以 `codex` skill 为准，不重复发明

### handoff 指令固定三段（拼在 spec 后面）

1. **自测**：实现完自己跑验收命令，没通过不许 commit、不许报告完成
2. **commit**：自测通过后自己 commit，信息清晰准确
3. **删除禁令**：禁止删除任何文件。如需删除，把"待删文件 + 理由"写进最终报告，不得自己动手

## 验收（双测制）

1. Codex 自测 → 通过 → commit → 报告完成
2. **架构师独立复测**同一套验收命令——命令从 spec 里取，不抄 Codex 报告里声称跑过的
3. **git diff 越界审查**：动了 spec 外文件、无关重构、偷改配置 → 打回
4. 打回重做 ≤2 次（每次附失败输出 + 缺陷清单）；仍失败 → 升级用户

**升级三件套**：Codex 卡在哪 / 失败证据（测试输出、报错）/ 三个选项（改 spec 再战、架构师手动接管、放弃）。

## 删除规则（最高优先级）

- 从 Codex 报告里把"待删除清单"**单独拎出来**报给用户（文件名 + 理由）
- 用户批准后架构师执行删除；未批准 → 文件保留，任务不算完成
- 移动/重命名不算删除，但 diff 审查可见，越界照打回

## 完成报告

- 改了哪些文件
- 测试结果（架构师复测的真实输出，不是 Codex 的转述）
- 待删除清单（如有，等批准）
- commit 摘要

## Pitfalls

- Codex 忽略 `OPENAI_BASE_URL`——指向第三方模型的配置无效，它只认 OpenAI 系
- 非 git 仓库 Codex 直接拒绝运行
- 网关/服务上下文里 `workspace-write` 沙箱可能失败（bubblewrap/uid map 错误）→ 改用 `--sandbox danger-full-access`，用进程边界当安全层（见 `codex` skill gateway caveat）
- 用户的验收文化：接口接通 ≠ 完成；真实端到端运行结果才算数。宁可打回，不可虚报
