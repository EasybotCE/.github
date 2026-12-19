<div align="center">

<img src="../EZCE.svg" alt="EasybotCE" width="120" />

# EasybotCE

**由社区驱动的开放 EasyBot —— 旨在构建一个更加自由的环境**

[EasyBot 文档](https://docs.inectar.cn/docs/easybot/intro/) · [Core](https://github.com/EasybotCE/Core) · [EasybotCE-Bukkit](https://github.com/EasybotCE/EasybotCE-Bukkit) · [mod-and-plugin](https://github.com/EasybotCE/mod-and-plugin)

</div>

## 关于

EasybotCE（EasyBot Community Edition）是社区驱动维护的开放版 [EasyBot](https://docs.inectar.cn/docs/easybot/intro/)。项目以 Go 编写核心服务、Vue 3 构建网页管理台，并提供 Minecraft 服务端插件与模组接入能力，目标是让部署、扩展和使用更加自由开放。

## 仓库导航

| 仓库 | 说明 |
| --- | --- |
| [Core](https://github.com/EasybotCE/Core) | 主程序：Go 管理 API + Vue 3 网页管理台，默认使用 SQLite，便携包解压即用 |
| [EasybotCE-Bukkit](https://github.com/EasybotCE/EasybotCE-Bukkit) | Minecraft 服务端插件，通过 WebSocket 接入 Core，实现游戏与 QQ 群之间的消息同步 |
| [mod-and-plugin](https://github.com/EasybotCE/mod-and-plugin) | 模组与插件代码：Gradle 多模块，包含共享 `api`、Bukkit 插件与 Fabric 模组 |
| [.github](https://github.com/EasybotCE/.github) | 组织主页与社区公共配置 |

## 核心特性（Core）

- **开箱即用**：便携包内置程序与管理台页面，默认使用 SQLite，无需安装 Go、Node.js 或数据库服务
- **消息适配**：支持 OneBot 11 正向 WebSocket 与 QQ 官方 Bot
- **Minecraft 接入**：在管理台添加服务器并生成桥接令牌，配合服务端插件使用
- **多种存储**：支持 SQLite、MySQL、PostgreSQL
- **令牌登录**：非本地监听时使用登录令牌认证，配置与升级方式见 Core 文档

> 各功能的实现与验收进度以 [Core README](https://github.com/EasybotCE/Core#readme) 及 [后续开发计划](https://github.com/EasybotCE/Core/blob/main/REMAINING_PLAN.md) 为准。

## 快速开始

1. 在 [Core Releases](https://github.com/EasybotCE/Core/releases) 下载对应系统的便携包，或按 Core README 从源码构建
2. 解压到可写目录：Windows 双击 `easybotce.exe`，Linux 运行 `./easybotce`
3. 浏览器打开 `http://127.0.0.1:5001` 进入管理台
4. 按 [EasybotCE-Bukkit 文档](https://github.com/EasybotCE/EasybotCE-Bukkit#readme) 安装插件并在 Core 中配置服务器与同步规则

## 参与贡献

欢迎提交 Issue 和 Pull Request。贡献前请阅读 [贡献规范](https://github.com/EasybotCE/Core/blob/main/CONTRIBUTING.md) 与 [协作约定](https://github.com/EasybotCE/Core/blob/main/AGENTS.md)，建议使用中文说明提交与 PR；使用 AI 辅助贡献时请按规范披露工具及用途。

## 许可证

各仓库许可证以仓库内 `LICENSE` 为准：Core 采用 [CC BY-NC 4.0](https://github.com/EasybotCE/Core/blob/main/LICENSE)（禁止商业使用），mod-and-plugin 采用 Apache-2.0。分享或改编时请保留 EasybotCE 署名与来源，并附上许可证链接。
