# CodeCoverageHub

**简体中文** | [English](README.md)

**连接覆盖率采集、分析与代码评审的统一平台。**

CodeCoverageHub 将测试执行产生的覆盖率数据与 Git 变更关联，在 Web 报告和 GitLab Merge Request 中展示逐行覆盖情况，帮助开发者与测试人员了解当前变更是否被执行过。

平台面向真机测试与人工测试中的运行时覆盖率采集，不依赖测试时开启 IDE 覆盖率会话。iOS 基于 LLVM 源码覆盖率，Android 基于 JaCoCo，主要面向 Kotlin，也兼容 Java；服务端将运行证据与 Git 变更关联，计算增量覆盖率并提供逐行展示。

平台按采集技术与组件职责拆分仓库。目前已实现 iOS / LLVM 和 Android / JaCoCo 链路；未来计划接入 Go 服务等运行环境。**Go 支持尚未实现**，通用命名不代表已经支持所有语言或平台。

本仓库是平台文档与导航入口。四个组件分别维护源码、版本与发布。Android 当前支持内部主进程 Coverage Debug，源码链路实现不代表远程 AAR 已发布、所有宿主兼容或部署已启用；不支持 Release / R8、Native、多进程或动态代码。精确边界见 [Android README](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.zh-CN.md)。

构建测试包前，请先检查 [首次试用条件](docs/getting-started.md#首次试用前)，尤其是单独获取的 iOS 构建工具与 Android 源码构建的分析依赖。

## 平台与组件仓库

| 组件 | 仓库 | 职责与当前适用范围 |
| --- | --- | --- |
| 平台入口 | [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) | 平台介绍、架构图、组件导航与接入指南 |
| 统一服务端 | [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) | 接收 Build / Run，执行 LLVM 或 JaCoCo 分析，关联 Git 变更，存储并提供报告 |
| GitLab 浏览器扩展 | [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension) | 在 GitLab MR diff 中展示服务端提供的逐行覆盖结果；双端共用 |
| JaCoCo 采集组件 | [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit) | 当前面向 Android Coverage Debug：运行时采集、构建工具及分析 helper |
| LLVM 采集组件 | [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit) | 当前面向 iOS：SDK 本地采集、持久化及用户主动上传 |

## 能做什么

- 将 GitLab MR、测试 Build 和采集 Run 关联成可追踪的测试周期。
- 在设备上采集并保存覆盖数据，由用户主动上传；服务端异步分析。
- 独立分析每个 Build，在证据充分时继承未改动代码的历史覆盖结果。
- 在同一个 Web 服务和同一个 GitLab 扩展中展示 iOS 与 Android 结果。
- 区分已覆盖、未覆盖、不可测与未知，避免把缺少证据误认为已覆盖。

覆盖率反映代码是否执行，不证明业务结果正确。当前移动端主要面向内部测试构建与可信内网，具体支持范围见各组件文档。

## 架构概览

```mermaid
flowchart LR
    Build["构建工具<br/>固定源码版本并注册 Build"]
    LLVM["LLVMCoverageKit<br/>当前：iOS / LLVM"]
    JaCoCo["JaCoCoCoverageKit<br/>当前：Android / JaCoCo"]
    Server["CodeCoverageServer<br/>接收 · 分析 · 存储"]
    Web["Web 报告"]
    Extension["GitLabCoverageExtension<br/>MR 逐行覆盖展示"]
    GitLab["GitLab<br/>MR 与 Git 版本身份"]

    Build -->|"Build 身份与分析产物"| Server
    LLVM -->|"用户主动上传 Run"| Server
    JaCoCo -->|"用户主动上传 Run"| Server
    Server --> Web
    Server -->|"只读报告 API"| Extension
    Server -->|"只读 MR 查询"| GitLab
    GitLab -.->|"MR diff 页面"| Extension
```

详细的数据流、职责边界及后续语言接入原则见 [平台架构](docs/architecture.md)。

## 从哪里开始

| 你的目标 | 阅读入口 |
| --- | --- |
| 第一次部署或接入平台 | [接入指南](docs/getting-started.md) |
| 理解组件如何协作 | [平台架构](docs/architecture.md) |
| 查找组件仓库与公开文档 | [仓库与文档导航](docs/repositories.md) |
| 提交问题或跨仓库改动 | [协作指南](CONTRIBUTING.md) |
| AI 快速理解平台 | [llms.txt](llms.txt)：职责、数据流、状态与权威文档索引 |
| 使用 Coding Agent 维护项目 | [AGENTS.md](AGENTS.md)：阅读路由与操作约定 |

建议先部署服务端并注册业务项目，再接入对应采集组件，最后按需安装 GitLab 扩展。仅查看 Web 报告不需要安装扩展。

## 版本与协议

四个组件独立发布，不要求版本号相同。选择兼容的 SDK、构建工具、分析引擎和服务端；GitLab 扩展还需要匹配报告协议。准确的兼容要求由各组件维护，本仓库不复制接口字段或内部实现。

平台入口：[github.com/cx-z/CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub)。

## 许可

本仓库自有内容采用 [Apache License 2.0](LICENSE)。第三方依赖及其派生组件保留各自的许可证与声明，本仓库许可证不替代这些条款。
