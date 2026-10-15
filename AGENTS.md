# AGENTS.md | AI 编码 Agent 指引

**English** — Guidance for AI coding agents working in this repository. Read this file before making changes.

**简体中文** — 面向在本仓库工作的 AI 编码 agent 的指引。改动前请先阅读本文件。

## Project Overview | 项目概述

| Field | Value | 说明 |
| --- | --- | --- |
| Purpose | TODO: one-paragraph description of the project. | TODO：用一段话说明项目做什么。 |
| Stack | TODO: language, frameworks, runtime versions. | TODO：语言、框架、运行时版本。 |
| Layout | TODO: where the entry point, core modules, and tests live. | TODO：入口、核心模块与测试所在目录。 |

## Build & Test | 构建与测试

| Step | Command | 说明 |
| --- | --- | --- |
| Setup | `TODO` | 安装依赖。 |
| Build | `TODO` | 构建项目（如适用）。 |
| Test | `TODO` | 运行测试，提交前必须通过。 |
| Lint | `TODO` | 代码风格检查（如适用）。 |

- Run the test command before every commit and report the result honestly.
- 每次提交前运行测试命令，并如实报告结果。

## Commit Convention | 提交规范

- Use [Conventional Commits](https://www.conventionalcommits.org): `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- 使用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：`feat`、`fix`、`docs`、`refactor`、`test`、`chore`。
- Language: stay consistent with the existing commit history of this repository (Chinese or English).
- 语言：与本仓库既有提交历史保持一致（中文或英文）。

## Forbidden | 禁区

| Rule | English | 简体中文 |
| --- | --- | --- |
| Secrets | Never commit secrets, tokens, passwords, or `.env` files. | 绝不提交密钥、token、密码或 `.env` 文件。 |
| Personal data | Never commit personal data of real users; use synthetic fixtures. | 绝不提交真实用户的个人数据，使用虚构的测试数据。 |
| Large files | Never commit large binaries; use releases or external storage. | 不提交大二进制文件，使用 Release 或外部存储。 |
| Governance files | Do not change `LICENSE`, governance, or org-level config without an explicit request. | 未获明确要求，不改 `LICENSE`、治理文件或组织级配置。 |

## AI Assistance Disclosure | AI 辅助声明

- Every AI-assisted pull request must disclose, per the org AI Assistance Policy: the model or tool used, the assisted parts, the cross-checking method, the tests actually run, and the contributor's understanding of the final solution.
- 每个 AI 辅助的 PR 须按组织 AI 辅助政策声明：所用模型或工具、AI 参与的部分、交叉验证方式、实际运行的测试，以及贡献者对最终方案的理解。
- Never submit AI output blindly; verify it builds and passes tests first.
- 绝不盲信 AI 输出，先验证能构建并通过测试。

| Language | Policy | 政策 |
| --- | --- | --- |
| English | [AI Assistance Policy](https://github.com/CUMT-Alethic-Insight-Lab/governance-public/blob/main/docs/en/ai-assistance-policy.md) | — |
| 简体中文 | — | [AI 辅助政策](https://github.com/CUMT-Alethic-Insight-Lab/governance-public/blob/main/docs/zh-CN/ai-assistance-policy.md) |
