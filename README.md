# iplanetcn.github.io

[![Build Status](https://github.com/iplanetcn/iplanetcn.github.io/actions/workflows/build.yaml/badge.svg)](https://github.com/iplanetcn/iplanetcn.github.io/actions/workflows/build.yaml)
[![Pages](https://github.com/iplanetcn/iplanetcn.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/iplanetcn/iplanetcn.github.io/actions/workflows/pages/pages-build-deployment)

[John's Blog](https://iplanetcn.github.io/) — 基于 [Hexo](https://hexo.io/) 与 [NexT](https://theme-next.js.org/) 的个人博客源码。

## 技术栈

| 项目 | 说明 |
|------|------|
| 框架 | Hexo `^8.1.2` |
| 主题 | hexo-theme-next `^8.29.1`（scheme: Mist，暗色模式） |
| 包管理 | Yarn（也可用 npm） |
| 部署 | GitHub Actions → GitHub Pages |
| Node | 建议 Node.js 22+（与 CI 一致） |

## 分支说明

| 分支 | 用途 |
|------|------|
| `source` | 博客源码（日常开发与推送分支） |
| `master` | 静态站点产物 / GitHub Pages 发布相关 |

推送到 `source` 后，[GitHub Actions](.github/workflows/build.yaml) 会自动执行 `hexo generate`，并将 `public/` 部署到 GitHub Pages。

## 快速开始

### 环境要求

- [Node.js](https://nodejs.org/) 22+
- [Yarn](https://yarnpkg.com/)（推荐）或 npm
- （可选）全局安装 Hexo CLI：`yarn global add hexo-cli`

### 安装依赖

```bash
git clone https://github.com/iplanetcn/iplanetcn.github.io.git
cd iplanetcn.github.io
git checkout source
yarn install
```

### 本地预览

```bash
# 清理缓存与已生成文件
yarn clean
# 或: hexo clean

# 生成静态文件并启动本地服务器（默认 http://localhost:4000）
yarn server
# 或: hexo server
```

常用组合：

```bash
hexo clean && hexo generate && hexo server
```

开发时可用草稿与自动刷新：

```bash
hexo server --draft    # 预览草稿
hexo server -p 5000    # 指定端口
```

## npm / yarn 脚本

与 `package.json` 中定义一致：

| 命令 | 等价 Hexo 命令 | 说明 |
|------|----------------|------|
| `yarn build` | `hexo generate` | 生成静态站点到 `public/` |
| `yarn clean` | `hexo clean` | 清理缓存与 `public/` |
| `yarn server` | `hexo server` | 启动本地预览服务 |
| `yarn deploy` | `hexo deploy` | 通过 git 部署（见下方「手动部署」） |

## Hexo 常用操作

### 新建文章

```bash
hexo new "文章标题"
# 生成: source/_posts/文章标题.md
```

指定布局或路径：

```bash
hexo new post "文章标题"
hexo new draft "草稿标题"          # 草稿，位于 source/_drafts/
hexo new page "about"              # 独立页面，位于 source/about/
```

文章 Front Matter 示例：

```yaml
---
title: 文章标题
date: 2026-03-14 12:00:00
categories:
  - 分类名
tags:
  - 标签1
  - 标签2
---
```

本仓库开启了 `post_asset_folder: true`，新建文章时会同时创建同名资源目录，便于存放配图等资源。

### 发布草稿

```bash
hexo publish "草稿标题"
# 将 source/_drafts/ 下的草稿移到 source/_posts/
```

### 生成与清理

```bash
hexo generate          # 生成到 public/
hexo generate --watch  # 监听文件变化并重新生成
hexo clean             # 删除 public/ 与 db.json 等缓存
```

### 分类与标签页

分类、标签由生成器自动产出；源码侧对应目录为 `source/categories`、`source/tags`。站点配置见 `_config.yml` 中的 `category_dir` / `tag_dir`。

## 配置说明

| 文件 | 作用 |
|------|------|
| `_config.yml` | Hexo 站点配置（标题、链接、目录、部署等） |
| `_config.next.yml` | NexT 主题配置（推荐修改此文件，避免主题包内冲突） |
| `scaffolds/` | 新建文章 / 页面 / 草稿的模板 |
| `source/` | 文章、页面与静态资源 |
| `themes/` | 主题相关（NexT 主要通过 npm 依赖与 `_config.next.yml` 配置） |

更多官方文档：

- [Hexo 配置](https://hexo.io/docs/configuration.html)
- [Hexo 写作](https://hexo.io/docs/writing.html)
- [Hexo 命令](https://hexo.io/docs/commands.html)
- [NexT 主题文档](https://theme-next.js.org/)

## 部署

### 自动部署（推荐）

1. 在 `source` 分支提交并推送改动  
2. Actions 工作流 `Build and Deploy Hexo Blog` 自动构建并发布  
3. 站点地址：<https://iplanetcn.github.io/>

### 手动部署

若本地使用 `hexo-deployer-git`：

```bash
yarn clean
yarn build
yarn deploy
```

部署目标在 `_config.yml`：

```yaml
deploy:
  type: git
  repo: https://github.com/iplanetcn/iplanetcn.github.io.git
  branch: master
```

> 日常协作请优先推送 `source` 走 CI，避免与 Actions 产物互相覆盖。

## 目录结构

```text
.
├── .github/workflows/   # CI：构建并部署 GitHub Pages
├── scaffolds/           # hexo new 模板
├── source/
│   ├── _posts/          # 博文
│   ├── images/          # 图片等静态资源
│   ├── categories/
│   ├── tags/
│   └── ...
├── themes/
├── _config.yml          # Hexo 主配置
├── _config.next.yml     # NexT 主题配置
├── package.json
└── public/              # 生成产物（勿手改，可忽略入库）
```

## License

源码与博文内容归作者所有。框架与主题请遵循各自开源协议。
