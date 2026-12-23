# dcu-docs

本目录记录 Croqtile（仓库名 `croqtile-dcu`）编译器的项目分析、使用方法、编译调用链路，以及 HIP 后端（`-t hip`）的生成与端到端编译指南。

所有文档维护在 `dcu-docs` 分支上。

## 文档索引

| 文档 | 内容 |
|------|------|
| [01-project-overview.md](01-project-overview.md) | 项目定位、目录结构、编译器总体架构 |
| [02-usage.md](02-usage.md) | 构建方式、`choreo`/`copp` 命令行用法、输出模式、调试参数、测试 |
| [03-compile-pipeline-call-chain.md](03-compile-pipeline-call-chain.md) | 从 `main` 到产物的完整代码调用链路（含 Pass 顺序与关键源码位置） |
| [04-hip-usage.md](04-hip-usage.md) | HIP 目标：环境准备、构建、生成 HIP 源码、端到端编译/运行、架构与限制、DCU/DTK 注意事项 |

## 版本与基线

- 仓库版本：`VERSION.txt` = `1.0.11.pre-beta`
- 文档基线提交：`main` 分支 `515acbf8`（`fix(device): synchronize events and copies at the operation scope`）
