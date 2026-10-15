# CUMT Alethic Insight Lab Project Template

Reusable project template for repositories under CUMT Alethic Insight Lab.

CUMT Alethic Insight Lab 各仓库可复用的项目模板。

---

**English**

Use this repository as the starting point for new projects. It provides a minimal, clean structure with the organization conventions already in place, so a new repository starts consistent with the rest of the org.

**简体中文**

本仓库是新项目的起点。它提供最小、干净的结构，并已内置组织约定，使新仓库从一开始就与 org 内其他仓库保持一致。

## How to Use | 使用方法

| Step | English | 简体中文 |
| --- | --- | --- |
| 1 | Click **Use this template** on the repository page to create a new repository. | 在仓库页面点击 **Use this template** 创建新仓库。 |
| 2 | Clone the new repository locally. | 将新仓库克隆到本地。 |
| 3 | Follow the checklist below before the first real commit. | 在首次正式提交前，按下方检查清单逐项处理。 |
| 4 | Keep the structure minimal; add only what the project needs. | 保持结构精简，只添加项目真正需要的内容。 |

## New Repository Checklist | 新仓检查清单

- [ ] Rename the project: update the title and intro in `README.md`. / 修改名称：更新 `README.md` 的标题与简介。
- [ ] Set the repository description and website (if any) in the GitHub repo settings. / 在 GitHub 仓库设置中填写 Description 与 Website（如有）。
- [ ] Add topics so the repository is discoverable within the org. / 添加 Topics，便于在 org 内检索。
- [ ] Keep or adjust the license; the default is MIT. / 保留或调整许可证，默认为 MIT。
- [ ] Extend `.gitignore` for the project's language and toolchain. / 按项目语言与工具链扩展 `.gitignore`。
- [ ] Read the organization conventions: [governance-public](https://github.com/CUMT-Alethic-Insight-Lab/governance-public), [`.github` defaults](https://github.com/CUMT-Alethic-Insight-Lab/.github), and the [open-source policy](https://github.com/CUMT-Alethic-Insight-Lab/governance-public/blob/main/docs/en/open-source-policy.md). / 阅读组织规范：[governance-public](https://github.com/CUMT-Alethic-Insight-Lab/governance-public)、[`.github` 组织默认配置](https://github.com/CUMT-Alethic-Insight-Lab/.github) 与[开源规范](https://github.com/CUMT-Alethic-Insight-Lab/governance-public/blob/main/docs/zh-CN/open-source-policy.md)。
- [ ] Delete this checklist once the repository is set up. / 仓库配置完成后删除本清单。

## Structure | 目录结构

| Path | Purpose | 用途 |
| --- | --- | --- |
| `README.md` | Project overview and usage. | 项目简介与使用说明。 |
| `LICENSE` | MIT license. | MIT 许可证。 |
| `.gitignore` | Common ignores for Python and Node. | Python 与 Node 常用忽略规则。 |
| `docs/` | Project documentation. | 项目文档。 |

## Conventions | 约定

- Repository-specific rules may override organization defaults, but deviations must be stated clearly in the project README.
- 仓库可以覆盖组织默认规则，但必须在项目 README 中明确说明差异。
- Use [Conventional Commits](https://www.conventionalcommits.org) for commit messages.
- 提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/) 规范。

## License | 许可证

[MIT](LICENSE)
