# CodeCoverageHub AI 导航

**中文** | [English](AGENTS.en.md)

本仓库是 [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) 的公开平台介绍与导航仓库。它与四个源码组件共同组成平台；本仓库本身不提供运行时实现。

## 阅读顺序

1. 先读 [README.md](README.md)，理解当前支持范围和四个组件关系。
2. 架构问题读 [docs/architecture.md](docs/architecture.md)；接入问题读 [docs/getting-started.md](docs/getting-started.md)。
3. 按 [docs/repositories.md](docs/repositories.md) 进入负责组件的公开 README、知识库和 AI 维护说明（如有）。
4. 路由文档点名后再读取相关代码；不要全局扫描四个源码仓库。

## 组件路由

| 问题 | 入口 |
| --- | --- |
| 平台介绍、跨仓库关系、导航 | 本仓库 README 与 docs |
| API、Cycle / Build / Run、分析、存储、Web | [CodeCoverageServer 知识入口](https://github.com/cx-z/CodeCoverageServer/blob/main/knowledge/README.md) |
| Android 构建、运行时、helper | [JaCoCoCoverageKit README](https://github.com/cx-z/JaCoCoCoverageKit#readme)，再按任务读 build_tool / runtime / helper 的 README |
| iOS SDK 接入、采集、上传 | [LLVMCoverageKit Documentation](https://github.com/cx-z/LLVMCoverageKit/tree/main/Documentation)，按主题选篇 |
| iOS prepare / register 工具 | [LLVMCoverageKit 构建协作说明](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)；工具获取入口不明确时，通过 [SDK Issues](https://github.com/cx-z/LLVMCoverageKit/issues) 确认 |
| GitLab 页面与浏览器扩展 | [GitLabCoverageExtension README](https://github.com/cx-z/GitLabCoverageExtension#readme) 与其 `docs/dom-validation.md` |

读者仅浏览本仓库及其公开链接，就应能理解平台关系。跨仓库导航使用完整 GitHub URL，接入步骤以对应组件的公开文档为准。

## 维护约定

- 当前实现为 iOS / LLVM 和 Android / JaCoCo；Go 是未来方向，不描述为已支持。
- 接入说明中的 SDK 产品名、API 和协议字段以对应组件的公开文档为准。
- Hub 保存跨组件概览，组件仓库保存接口和实现的权威说明；代码是实现事实的最终来源。
- 改动跨组件契约前，读取服务端不变量和相关组件文档；同步修改对应权威资料及 Hub 中受影响的概览。
- 不将运行配置、凭证、数据库、设备标识、采集文件、内部日志或一次性验证记录加入 Hub。
- Hub 每篇文档提供同路径的中文 `.md` 与英文 `.en.md`；顶部切换对应语言，正文与 Hub 内部导航保持当前语言。更新一版时同步另一版，包括架构图和章节链接。
- 不复制四个组件源码到 Hub，不自动引入 submodule，不把文档导航任务扩大为组件实现修改。

公开文档只依赖本仓库文件与可访问的外部资料。缺少公开获取说明的工具，应链接对应组件的 Issue 入口说明接入前置条件。

- 本地源码资源与相对工具配置以所属 Git 仓库根目录为基准，不依赖 cwd 或共同父目录名称；见 CONTRIBUTING.md 的路径约定。
