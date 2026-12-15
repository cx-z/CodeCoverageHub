# 仓库与文档导航

**中文** | [English](repositories.en.md)

[返回平台首页](../README.zh-CN.md) · [接入指南](getting-started.md)

## 平台入口与组件文档

平台由 [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) 文档入口和四个组件仓库组成。Hub 维护平台关系，组件仓库维护源码与具体使用说明。

| 仓库 | 首读入口 | 继续阅读 |
| --- | --- | --- |
| [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) | [README](../README.zh-CN.md) | [平台架构](architecture.md)、[接入指南](getting-started.md) |
| [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) | [README](https://github.com/cx-z/CodeCoverageServer/blob/main/README.zh-CN.md) | [部署](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/runtime_deployment.md)、[项目登记](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/project_registry.md)、[日常流程](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/daily_workflow.md)、[AI 知识入口](https://github.com/cx-z/CodeCoverageServer/blob/main/knowledge/README.md) |
| [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension) | [README](https://github.com/cx-z/GitLabCoverageExtension/blob/main/README.zh-CN.md) | [DOM 校验](https://github.com/cx-z/GitLabCoverageExtension/blob/main/docs/dom-validation.md)、[隐私说明](https://github.com/cx-z/GitLabCoverageExtension/blob/main/PRIVACY.md) |
| [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit) | [README](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.zh-CN.md) | [构建工具](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md)、[运行时 SDK](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/runtime/README.md)、[分析 helper](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/helper/README.md) |
| [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit) | [接入起步](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/GettingStarted.md) | [Build metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)、[运行行为](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/RuntimeBehavior.md)、[排障](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/Troubleshooting.md) |

以上链接指向各仓库 `main` 分支，适合了解当前源码。实际部署时应选择兼容版本，并查阅该版本对应的文档，而不是默认将全部 `main` 当成已发布的软件包。

## 获取组件与选择版本

从上表中的公开仓库获取源码，并按对应仓库的 Release、标签或文档选择兼容版本。各组件的构建依赖、安装步骤和工具要求由其公开文档维护。

Hub 是独立的文档仓库。阅读平台介绍与架构无需下载其他组件，部署时按所需功能选择对应组件。

iOS 构建流程需要兼容的 `coveragectl`，具体协作见 [Build and Metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)。若所选版本未提供公开获取入口，请通过 [LLVMCoverageKit Issues](https://github.com/cx-z/LLVMCoverageKit/issues) 确认工具可用性后继续接入。

## 根据问题找维护位置

| 问题 | 首选仓库或资料 |
| --- | --- |
| 平台介绍、架构关系、导航链接 | CodeCoverageHub |
| 服务启动、项目登记、Cycle / Build / Run、报告分析 | CodeCoverageServer |
| Android 构建、采集队列、AAR、JaCoCo helper | JaCoCoCoverageKit；协议问题同时查服务端 Android 文档 |
| iOS SDK 依赖、采集、上传、metadata 读取 | LLVMCoverageKit |
| iOS prepare / register、Archive 产物协作 | [LLVMCoverageKit 构建协作说明](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)；接口问题同时查 CodeCoverageServer |
| MR 页面无标记、扩展权限或 DOM 适配 | GitLabCoverageExtension；报告不存在时先检查服务端 |

源码版本、依赖安装、设备验收与线上启用是不同状态。某个阶段验证成功不意味着已经发布 SDK 或部署到你的服务。
