<p align="center"><img src="assets/logo.webp" width="192" height="192" alt="PR & Release Workspace logo"></p>

<h1 align="center">PR &amp; Release Workspace</h1>

<p align="center">Review pull requests, diffs and local notes in DSH, then verify each release fact from merge to the live market.</p>

<p align="center"><a href="https://github.com/tangyixiao/dsh-pr-release-workspace"><img src="docs/assets/banner-en.svg" width="100%" alt="PR &amp; Release Workspace — Project and usage guide"></a></p>

<p align="center"><a href="README.zh.md">简体中文</a> · <a href="README.md">English</a></p>

[![Stars](https://img.shields.io/github/stars/tangyixiao/dsh-pr-release-workspace?style=flat)](https://github.com/tangyixiao/dsh-pr-release-workspace/stargazers) [![CI](https://img.shields.io/github/actions/workflow/status/tangyixiao/dsh-pr-release-workspace/ci.yml?branch=main)](https://github.com/tangyixiao/dsh-pr-release-workspace/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/tangyixiao/dsh-pr-release-workspace)](LICENSE) [![npm](https://img.shields.io/npm/v/dsh-pr-release-workspace)](https://www.npmjs.com/package/dsh-pr-release-workspace)

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-1-en-dark.svg"><img src="docs/assets/feature-1-en-light.svg" width="260" alt="Pull requests together: Independent authored, review and team lists"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-2-en-dark.svg"><img src="docs/assets/feature-2-en-light.svg" width="260" alt="Diffs and local notes: Resolve PR links and keep notes locally"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/feature-3-en-dark.svg"><img src="docs/assets/feature-3-en-light.svg" width="260" alt="Release evidence: Merge, package, Release and market facts"></picture>
</p>

## Get started

In Desktop, install the published npm package by name through Extensions → Plugin Management → Add Plugin. This keeps online updates available; local `.tgz` installs are for previews and manual recovery. For a Web profile you explicitly control:

```sh
dsh plugin --profile web add dsh-pr-release-workspace@0.1.17
```

Install and sign in to GitHub CLI with `gh auth login`. Open Pull requests and paste a PR URL or `owner/repo#123`; team lists require the relevant `read:org` permission.

## Status and compatibility

| Item | Current source of truth |
| --- | --- |
| Source version | `0.1.17` · see [package.json](package.json) |
| Distribution | `npm` · [Releases](https://github.com/tangyixiao/dsh-pr-release-workspace/releases) |
| DSH | `>=0.2.2-rc.1 <0.3.0-0 \|\| 0.3.0-rc.2 \|\| 0.3.0-rc.3 \|\| 0.3.0-rc.4 \|\| 0.3.0-rc.5 \|\| 0.4.0-rc.1 \|\| 0.4.0-rc.2` |
| Node.js | `>=22` |
| Development | [Open issues](https://github.com/tangyixiao/dsh-pr-release-workspace/issues?q=is%3Aissue+is%3Aopen) · [CI](https://github.com/tangyixiao/dsh-pr-release-workspace/actions) |

The host must provide synchronous `connection.requestRejection` and `connection.admit` APIs; only the authenticated owner may use these routes. Hosts lacking either API cannot serve panel data. GitHub reads use your existing gh session. Local notes are not automatically posted as GitHub comments, and a merged PR does not establish package or market publication.

The workspace displays PR lifecycle, CI and review status separately and renders Markdown descriptions, comments and notes. Search, tabs and status text remain styled when older hosts lack shared components.

[Detailed usage, configuration and troubleshooting](docs/guide.en.md)

## Development and participation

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

The external chart uses real star records and may be cached or unavailable; no development percentage is inferred.

## Origin and licenses

[Software license](LICENSE) · [Logo artwork and attribution](assets/NOTICE.md)

Software retains its existing license. Whale-girl derivative artwork is separately CC BY-NC-SA 4.0 with the attribution chain for 上善, ZipZipPipe and Small-tailqwq.

## Project website

Download or clone this repository, then open the [English homepage](project-website/site/en/index.html) or [中文首页](project-website/site/index.html) in your browser. Both versions work offline.
