# 接入指南

**中文** | [English](getting-started.en.md)

[返回平台首页](../README.zh-CN.md) · [架构](architecture.md) · [仓库导航](repositories.md)

本指南给出从部署服务到查看覆盖结果的顺序。当前可接入 iOS / LLVM 与 Android / JaCoCo；Go 服务尚无可用接入流程。命令中的占位路径和标识需要由部署者替换。

## 首次试用前

当前接入流程需要从源码构建并手动配置。先确认以下条件；源码中的版本号、Git 标签与已发布 Release 是不同状态。

| 检查项 | 继续前需要具备的条件 |
| --- | --- |
| 业务项目 | 服务端可读取的 GitLab 业务仓库、测试 MR，以及设备可访问的可信内网服务。Hub/SDK 仓库不是被测业务项目。 |
| iOS 构建工具 | 匹配的 `coveragectl` 与 Xcode。公开 LLVM SDK 仓库不包含 coveragectl，也没有它的下载/安装入口；尚未获得工具时，先通过 [SDK Issues](https://github.com/cx-z/LLVMCoverageKit/issues) 确认可用性，再尝试 iOS 完整接入。 |
| Android 构建工具 | 与文档工具链匹配的 JDK 21、Gradle、Android SDK，源码构建的 AAR/helper 及匹配的服务端源码。见 [源码构建命令](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.zh-CN.md#从源码构建运行时与分析工具)。 |
| 兼容版本 | 固定实际验证的组件 Git 提交或标签。服务端/helper 源码身份不匹配可能使 Android 分析不可用，不要将旧安装与改动后的 helper 源码混用。 |

接入后验证一个完整闭环：安装一个已注册的测试 Build，执行一条已知变更行，上传 Run，确认 Web 报告及可选的 MR 标记与该行一致。反馈问题时提供组件版本及脱敏复现步骤。健康检查、编译成功或上传回执都不能单独证明此闭环成功。

## 1. 准备组件与环境

按 [仓库与文档导航](repositories.md) 选择所需组件及版本。四个组件不是 App 必须同时依赖的四个库：宿主只接入对应采集 SDK；服务端独立运行；GitLab 扩展按需安装。

| 接入目标 | 需要准备 |
| --- | --- |
| 公共服务 | 服务端支持的 Python / Git 环境、可读取的业务源码仓库、GitLab 访问配置、独立 runtime 目录 |
| iOS | 宿主支持的 Xcode、LLVM SDK、兼容的 coveragectl；当前 SDK 面向 iOS 15+ Swift 宿主 |
| Android | 组件文档要求的 JDK / Gradle / AGP / Android SDK、独立 runtime AAR、匹配的 JaCoCo helper |
| MR 内展示 | 受支持的 Chrome 与 GitLab diff 页面、可从浏览器访问的服务端地址 |

先核对所选版本的组件 README。当前 Android 主进程 Coverage Debug 有明确支持边界，不应将 Release / R8、Native、多进程或动态代码默认视为支持。Android AAR 和 helper 需要按组件文档构建，不能假定已经发布到远程制品仓库。

## 2. 配置并启动服务端

在 CodeCoverageServer 仓库中，以 [部署说明](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/runtime_deployment.md) 为准完成以下步骤：

1. 将 `config/server.example.json` 复制为机器本地的 `config/server.json`，设置独立 runtime 目录的绝对路径。
2. 将项目登记示例复制到 runtime 目录，填写真实业务项目的源码仓库、GitLab 身份和平台信息；不是登记 SDK 自己的 GitHub 地址。
3. 配置 GitLab 只读查询、Git 读取凭证及所需分析依赖。Android 需要额外安装并配置有效的 JaCoCo helper / JDK；iOS 需要相应 LLVM 工具环境。
4. 首次部署按服务端说明在停服状态创建管理员，再运行 `./start_coverage_server.sh`。
5. 打开服务端的 `/login/`，登录并进入 `/cycles/`；确认设备和浏览器能访问配置的服务地址。

服务端示例、账号管理和运行配置可能随版本变化，完整流程见 [日常使用](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/daily_workflow.md) 与 [项目登记](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/project_registry.md)。

`/health` 成功只表示 HTTP 服务可达，不证明项目已登记、分析依赖有效或已有覆盖报告。跨设备访问时，`127.0.0.1` 指向访问设备自身，不能代替部署机器的内网地址。

## 3. 创建测试 Cycle

在 `/cycles/` 提交已登记业务项目的 GitLab MR URL，复制页面返回的 `cycle_id`。构建工具使用这个 Cycle 注册后续 Build。

业务源码仓库必须可由服务端按固定 Git 身份读取；GitHub 上的四个基础组件仓库与被测试的业务仓库是不同对象。

## 4A. 接入 iOS / LLVM

先读 [Getting Started](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/GettingStarted.md) 和 [Build and Metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md)。

1. 添加 `https://github.com/cx-z/LLVMCoverageKit.git` 依赖，按所选版本接入 `CodeCoverageKit` 产品；Swift 中使用 `import CodeCoverageKit`。
2. 在内部测试配置中启用宿主自身的 coverage mapping，接入启动调用和 Debug 控制台入口。要求 Release 物理排除 SDK 时，按组件文档选择支持配置隔离的接入方式。
3. 按 SDK 构建协作说明准备兼容的 `coveragectl`。若所选版本的公开资料未提供工具获取入口，请通过 [LLVMCoverageKit Issues](https://github.com/cx-z/LLVMCoverageKit/issues) 确认获取方式与兼容性后，再继续构建注册。
4. 配置宿主项目并运行 `coveragectl prepare`，使用产出的 metadata 路径执行 Archive；按宿主构建阶段把 metadata 注入 App Bundle。
5. 对同一构建上下文运行 `coveragectl register`，注册固定的 Archive 产物；导出 IPA 后按文档复核 metadata。
6. 安装已注册的 Coverage Debug 包，打开控制台确认 Cycle / Build，执行测试后主动上传。

普通 Debug / Release 不注入动态覆盖 metadata 或上传凭证。

## 4B. 接入 Android / JaCoCo

先读 [构建工具](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md)、[运行时](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/runtime/README.md) 和 [helper](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/helper/README.md)。

1. 按 JaCoCoCoverageKit 公开构建说明准备依赖，使用其要求的工具链构建 runtime AAR 和 helper。
2. 在真实服务上登记 Android 业务项目，并配置匹配的 helper / JDK。其他隔离环境中的验收结果不会自动迁入该服务。
3. 为一个干净、固定的业务源码版本创建私有构建上下文，选择完整的 Debug variant，并提供 Cycle 与宿主身份配置。
4. 按组件文档依次执行 `prepare → build → register`。当前命令入口是 `coverage_android`，构建时通过可选的 Gradle exporter 注入 runtime 和 metadata。
5. 安装注册并验证后的分发 APK，在宿主 Debug 菜单提供 SDK 控制台入口。
6. 执行测试，在控制台检查当前身份、待上传数据及服务地址，再主动上传。

使用同一份冻结产物重试注册与重新构建是两种操作；源码或产物变化需要新的构建上下文。不要把普通构建目录中的 APK 当成已验证分发包。

## 5. 查看 Web 报告

上传成功后，查看对应 Cycle 的分析状态，等待成功报告。服务端分析异步执行，接收 Run 成功不等于报告已成功生成。

确认报告绑定预期的项目、Build 与源码身份，并区分正式 Build 报告和当前 MR 逐行展示。新提交可能改变 diff；不能仅凭旧报告存在就认定最新 MR 已有适用结果。

SDK 当前的启动与生命周期采集主要在本地发生。健康检查、探测和上传是显式联网操作；日常测试需要主动上传覆盖数据。

## 6. 按需安装 GitLab 扩展

1. 获取 [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension) 的兼容版本。
2. 打开 `chrome://extensions`，启用开发者模式，加载包含 `manifest.json` 的目录；源码安装无需额外打包构建。
3. 在设置中填写服务地址，并按提示授权服务及当前 GitLab origin。
4. 服务端按扩展要求启用匿名只读报告访问。GitLab 访问凭证由服务端保管，扩展不需要 Token。
5. 打开受支持 MR 的最新 diff 页面，等待身份校验和适用报告加载。

目前扩展要求兼容的 API v1 / MR resolver schema 2，并有明确的 Chrome、GitLab HTTPS 和 DOM 支持范围；完整条件见 [扩展 README](https://github.com/cx-z/GitLabCoverageExtension/blob/main/README.zh-CN.md)。服务端和插件地址相同并不会自动创建项目、Cycle、Build 或报告。

## 完成接入的检查点

- 业务项目登记正确，服务端可读取该 MR 和固定源码对象。
- 对应引擎及工具依赖有效，而不只是服务 `/health` 可达。
- 已注册的 Build 与测试包、Cycle、源码版本一致。
- 测试后收到有效 Run，并产生成功分析结果。
- Web 报告可查看；使用扩展时，MR 最新 diff 能展示适用的逐行结果。

遇到问题按 [仓库导航](repositories.md#根据问题找维护位置) 定位负责组件。真实配置、Token、用户数据和采集产物保存在部署者的 runtime / 私有构建目录中；Hub 中只维护可公开复用的说明。
