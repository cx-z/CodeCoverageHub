# 平台架构

**中文** | [English](architecture.en.md)

[返回平台首页](../README.zh-CN.md) · [接入指南](getting-started.md) · [组件导航](repositories.md)

## 平台定位

CodeCoverageHub 组织覆盖率采集、构建身份、分析与展示。当前移动端链路围绕 GitLab MR 测试周期工作：注册业务项目，创建 Cycle，构建并注册 Build，执行测试并上传 Run，再查看当前变更的覆盖情况。

当前实现包括 iOS / LLVM 和 Android / JaCoCo。未来计划研究 Go 服务接入；此文不定义尚未实现的 Go 采集协议或部署方案。

Android 当前仅面向内部主进程 Coverage Debug（主要 Kotlin，兼容 Java）；Release / R8、Native、多进程及动态代码不在支持范围。源码实现、AAR 分发、依赖安装、真实部署与设备/资源验收分别判断，具体限制以 [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.zh-CN.md) 为准。

## 组件与数据流

```mermaid
flowchart TB
    subgraph Packaging["构建侧"]
        Host["业务源码与固定 Git 快照"]
        IOSBuild["iOS：coveragectl + Xcode<br/>prepare → Archive → register"]
        AndroidBuild["Android：构建工具 + Gradle<br/>prepare → build → register"]
        Host --> IOSBuild
        Host --> AndroidBuild
    end

    subgraph Runtime["当前采集侧"]
        IOS["LLVMCoverageKit<br/>iOS 本地 profile"]
        Android["JaCoCoCoverageKit<br/>Android 本地 exec"]
    end

    subgraph Backend["CodeCoverageServer"]
        API["项目登记 · Cycle / Build / Run 接口"]
        Storage["持久化与分析调度"]
        LLVM["LLVM 分析链"]
        JaCoCo["JaCoCo 分析链"]
        Report["Build 报告与 MR 逐行投影"]
        API --> Storage
        Storage --> LLVM
        Storage --> JaCoCo
        LLVM --> Report
        JaCoCo --> Report
    end

    IOSBuild -->|"身份与分析产物"| API
    AndroidBuild -->|"身份与分析产物"| API
    IOS -->|"主动上传 Run"| API
    Android -->|"主动上传 Run"| API
    Report --> Web["Cycle Web / 报告页面"]
    Report --> Extension["GitLabCoverageExtension"]
    API -->|"只读 MR 查询"| GitLab["GitLab"]
    GitLab -.->|"页面 diff 身份"| Extension
```

图中构建工具负责身份和产物协作，Xcode / Gradle 执行实际构建。iOS 构建协作见 [LLVMCoverageKit 文档](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)，Android 构建流程见 [JaCoCoCoverageKit 文档](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md)。

## 核心对象

| 对象 | 含义 |
| --- | --- |
| Project | 已登记的业务项目，确定平台类型、源码仓库与 GitLab 身份 |
| Cycle | 当前以某个已登记项目的 MR 为入口的测试周期 |
| Build | 绑定固定源码版本、构建身份和分析产物的一次测试构建 |
| Run | 归属于某个 Cycle / Build 的一次覆盖数据上传对象 |

SDK 上报的是运行证据，服务端负责验证身份、选择受信任的分析引擎并产出结果。Web 和扩展展示服务端的结论。

## 职责与边界

| 部分 | 负责 | 边界 |
| --- | --- | --- |
| Hub | 平台介绍、架构、接入路径与跨仓库导航 | 不存放组件源码或运行数据 |
| 构建工具 | 固定 Git 身份、导出分析材料、注入受限 metadata、注册 Build | 不以旧 Build 身份绑定新的构建产物 |
| 采集 SDK | 本地采集、持久化和主动上传 | 不计算 MR diff 或跨 Build 继承 |
| 服务端 | 验证、存储、调度、平台分析、报告与 MR 投影 | 不把健康检查通过视为业务项目已接入 |
| GitLab 扩展 | 校验页面适用性并渲染服务端结果 | 不自行计算覆盖率，不写入 GitLab |

宿主 App 依赖对应 SDK，服务端和浏览器扩展不进入宿主的依赖图。各组件的构建依赖、工具安装与兼容要求见 [公开文档导航](repositories.md)。

## 分析与展示原则

- **Build 隔离**：原始 profile / exec 的合并与分析限制在同一 Build；跨 Build 的结果继承需要可证明的源码、编译结构与映射证据。
- **引擎分派**：LLVM 和 JaCoCo 使用各自的分析链。缺少有效分析依赖时应明确不可用，不能转交不适用的引擎。
- **报告身份**：正式 Build 报告与当前 MR 逐行投影具有不同的比较上下文；不能将旧 Build 行号直接套到新的 diff。
- **证据状态**：已覆盖、未覆盖、不可测、未知分别呈现。缺少输入或验证失败不能生成覆盖命中。
- **双端共享**：iOS 与 Android 使用同一服务、Cycle 页面和浏览器扩展；仍需分别登记项目并接收真实的 Build / Run。

准确的接口、验证规则和覆盖率计算口径以 [服务端文档](https://github.com/cx-z/CodeCoverageServer/tree/main/docs) 与相应分析组件为准。

## 当前部署边界与未来扩展

当前平台主要用于可信内网中的内部测试。iOS 链路需要匹配的 Xcode / LLVM 环境；Android 链路需要匹配的 JDK、构建工具与已安装的 JaCoCo helper。SDK 发布、分析依赖安装与真实服务启用分别完成，克隆源码不等于部署成功。

Go 服务支持属于未来方向。接入时需要先确定采集时机、构建与源码身份、覆盖数据格式、进程生命周期及分析语义，再决定能复用哪些平台能力。移动端“用户点击上传”的交互不应直接当作 Go 服务的既定要求。

## 文档事实来源

- 平台关系与公开接入导航：本 Hub。
- HTTP / Build / Run / 报告契约：服务端 `docs/`；工程阅读路由：服务端 `knowledge/README.md`。
- SDK 接入与运行行为：各 Kit 的 README、Documentation 或 runtime 文档。
- MR 页面适配与扩展兼容：扩展 README 与 `docs/dom-validation.md`。

组件实现与本文冲突时，先定位组件文档和相关代码核实，再更新对应文档。Hub 保留跨仓库概览，不复制完整接口定义。
