<p align="center"><img src="assets/logo.webp" width="192" height="192" alt="PR & Release Workspace logo"></p>

<h1 align="center">PR &amp; Release Workspace</h1>

<p align="center">在 DSH 查看 PR、差异与本地批注，并逐项核对从合并到在线市场的发布证据。</p>

<p align="center"><a href="https://github.com/tangyixiao/dsh-pr-release-workspace"><img src="docs/assets/banner-zh-CN.svg" width="100%" alt="PR &amp; Release Workspace — 查看项目与使用说明"></a></p>

<p align="center"><a href="README.zh.md">简体中文</a> · <a href="README.md">English</a></p>

[![Stars](https://img.shields.io/github/stars/tangyixiao/dsh-pr-release-workspace?style=flat)](https://github.com/tangyixiao/dsh-pr-release-workspace/stargazers) [![CI](https://img.shields.io/github/actions/workflow/status/tangyixiao/dsh-pr-release-workspace/ci.yml?branch=main)](https://github.com/tangyixiao/dsh-pr-release-workspace/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/tangyixiao/dsh-pr-release-workspace)](LICENSE) [![npm](https://img.shields.io/npm/v/dsh-pr-release-workspace)](https://www.npmjs.com/package/dsh-pr-release-workspace)

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-1-zh-CN-dark.svg"><img src="docs/assets/feature-1-zh-CN-light.svg" width="260" alt="PR 集中查看: 个人、审查与团队列表独立读取"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-2-zh-CN-dark.svg"><img src="docs/assets/feature-2-zh-CN-light.svg" width="260" alt="差异与本地批注: 链接直达 PR，批注保存在本机"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-3-zh-CN-dark.svg"><img src="docs/assets/feature-3-zh-CN-light.svg" width="260" alt="发布证据链: 合并、包、Release、市场分别核对"></picture>
</p>

## 开始使用

Desktop：在“扩展 → 插件管理 → 添加插件”中输入已发布的 npm 包名，以便后续在线更新；本地 `.tgz` 用于预览和手动恢复。命令行示例用于你明确控制的 Web profile：

```sh
dsh plugin --profile web add dsh-pr-release-workspace@0.1.17
```

先安装并登录 GitHub CLI：`gh auth login`。打开左侧 Pull requests，粘贴完整 PR 链接或 `owner/repo#123`；团队列表需要对应 `read:org` 权限。

## 当前状态与兼容性

| 项目 | 当前依据 |
| --- | --- |
| 源码版本 | `0.1.17` · 以 [package.json](package.json) 为准 |
| 分发方式 | `npm` · [Releases](https://github.com/tangyixiao/dsh-pr-release-workspace/releases) |
| DSH | `>=0.2.2-rc.1 <0.3.0-0 \|\| 0.3.0-rc.2 \|\| 0.3.0-rc.3 \|\| 0.3.0-rc.4 \|\| 0.3.0-rc.5 \|\| 0.4.0-rc.1 \|\| 0.4.0-rc.2` |
| Node.js | `>=22` |
| 开发状态 | [Open issues](https://github.com/tangyixiao/dsh-pr-release-workspace/issues?q=is%3Aissue+is%3Aopen) · [CI](https://github.com/tangyixiao/dsh-pr-release-workspace/actions) |

宿主须提供同步的 `connection.requestRejection` 与 `connection.admit` API，路由仅允许已认证的 owner 使用；缺少任一 API 时面板无数据。GitHub 读取使用已有 `gh` 会话。本地批注不会自动发布为 GitHub 评论；合并 PR 也不会自动证明包或市场已更新。

工作台分别展示 PR 状态、CI 与审查结论，并渲染描述、评论和批注中的 Markdown。旧宿主缺少共享组件时，搜索、标签页与状态文字仍保留完整基础样式。

[详细使用、配置与故障排查](docs/guide.zh-CN.md)

## 开发与参与

```sh
npm ci --ignore-scripts
npm test
npm run build
node tools/check-repository.mjs
```

[Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Questions](https://github.com/tangyixiao/dsh-pr-release-workspace/discussions) · [Report a bug](https://github.com/tangyixiao/dsh-pr-release-workspace/issues/new/choose) · [Security](SECURITY.md) · [Maintenance](docs/maintenance.md)

## Star History

<picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=tangyixiao/dsh-pr-release-workspace&amp;type=date&amp;theme=dark&amp;legend=top-left"><img src="https://api.star-history.com/chart?repos=tangyixiao/dsh-pr-release-workspace&amp;type=date&amp;legend=top-left" width="900" alt="PR & Release Workspace Star History"></picture>

[Interactive chart](https://www.star-history.com/?repos=tangyixiao%2Fdsh-pr-release-workspace&type=date) · [GitHub Stars](https://github.com/tangyixiao/dsh-pr-release-workspace/stargazers)

图表由外部服务按真实星标数据生成，可能缓存或暂时不可用；未填造开发百分比。

## 来源与许可

[Software license](LICENSE) · [Logo artwork and attribution](assets/NOTICE.md)

软件保持原许可证；鲸鱼娘衍生美术单独采用 CC BY-NC-SA 4.0，并保留上善、ZipZipPipe、Small-tailqwq 的署名链。

## 项目网站

下载或克隆仓库后，用浏览器打开[中文首页](project-website/site/index.html)或 [English homepage](project-website/site/en/index.html)。两个版本都可以离线阅读。
