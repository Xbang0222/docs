<p align="center">
  <img src="logo/dark.png" alt="ruoli" height="60" />
</p>

<p align="center">
  <strong>ruoli 文档</strong> — AI 模型 API 中转平台文档站
</p>

<p align="center">
  <a href="https://docs.ruoli.dev">在线文档</a> ·
  <a href="https://ruoli.dev">控制台</a> ·
  <a href="https://status.ruoli.dev/status/all">服务状态</a>
</p>

---

## 关于

[ruoli](https://ruoli.dev) 提供多种模型的 API 接入。可用模型和接口取决于密钥分组、模型限制和渠道支持。

本仓库是 ruoli 的文档站源码，基于 [Mintlify](https://mintlify.com) 构建，支持中英双语。

## 文档内容

- [快速开始](https://docs.ruoli.dev/quickstart)涵盖注册、选模型、创建密钥和验证调用。
- 平台使用涵盖模型分组、充值计费、余额查询和常见问题。
- 工具接入涵盖 [Codex](https://docs.ruoli.dev/tools/codex)、[Claude Code](https://docs.ruoli.dev/tools/claude-code)、[CC Switch](https://docs.ruoli.dev/tools/cc-switch)、[Cherry Studio](https://docs.ruoli.dev/tools/cherry-studio) 和[通用 API 接入](https://docs.ruoli.dev/tools/general-access)。

## 项目结构

```text
ruoli-docs/
├── docs.json                  # Mintlify 配置
├── index.mdx                  # 介绍（中文）
├── quickstart.mdx             # 快速开始（中文）
├── platform/                  # 平台使用（中文）
│   ├── models-and-groups.mdx
│   ├── billing.mdx
│   ├── balance.mdx
│   └── faq.mdx
├── tools/                     # 配置工具（中文）
│   ├── cc-switch.mdx
│   ├── claude-code.mdx
│   ├── codex.mdx
│   ├── general-access.mdx
│   └── cherry-studio.mdx
├── legal/                     # 服务条款（中文）
├── en/                        # 英文版（镜像结构）
├── logo/                      # 品牌素材
└── images/                    # 截图
```

## 本地开发

> [!NOTE]
> 建议使用 Node.js 22 LTS。Mintlify CLI 不支持 Node.js 25。

```bash
npm i -g mint
mint dev
```

如果使用 Homebrew 安装了 Node.js 22，可在当前终端临时切换版本。

```bash
PATH="$(brew --prefix node@22)/bin:$PATH" mint dev
```

预览地址：[http://localhost:3000](http://localhost:3000)

发布前检查页面构建、链接和锚点。

```bash
mint validate
mint broken-links --check-anchors --check-external
```

## 发布

推送到 `main` 分支后，通过 [Mintlify GitHub App](https://dashboard.mintlify.com/settings/organization/github-app) 自动部署。

## MCP 服务

支持远程 MCP 的客户端可以使用 `https://docs.ruoli.dev/mcp` 连接文档。以客户端连接后列出的工具为准。
