# Repositories and documentation

[中文](repositories.md) | **English**

[Platform home](../README.en.md) · [Getting started](getting-started.en.md)

## Platform home and component documentation

The platform consists of the [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) documentation home and four component repositories. Hub describes platform relationships; component repositories maintain source code and detailed usage instructions.

| Repository | Start here | Read next |
| --- | --- | --- |
| [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) | [README](../README.en.md) | [Platform architecture](architecture.en.md), [getting started](getting-started.en.md) |
| [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) | [README](https://github.com/cx-z/CodeCoverageServer#readme) | [Deployment](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/runtime_deployment.md), [project registration](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/project_registry.md), [daily workflow](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/daily_workflow.md), [AI knowledge entry](https://github.com/cx-z/CodeCoverageServer/blob/main/knowledge/README.md) |
| [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension) | [README](https://github.com/cx-z/GitLabCoverageExtension#readme) | [DOM validation](https://github.com/cx-z/GitLabCoverageExtension/blob/main/docs/dom-validation.md), [privacy](https://github.com/cx-z/GitLabCoverageExtension/blob/main/PRIVACY.md) |
| [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit) | [README](https://github.com/cx-z/JaCoCoCoverageKit#readme) | [Build tools](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md), [runtime SDK](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/runtime/README.md), [analysis helper](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/helper/README.md) |
| [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit) | [Getting started](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/GettingStarted.md) | [Build metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md), [runtime behavior](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/RuntimeBehavior.md), [troubleshooting](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/Troubleshooting.md) |

These links target each repository's `main` branch and describe current source. For actual deployment, select compatible versions and consult their corresponding documentation. Do not assume that all `main` branches represent published packages.

## Obtaining components and selecting versions

Obtain source from the public repositories above and choose compatible versions using their releases, tags, or documentation. Each component's public documentation owns its build dependencies, installation steps, and tool requirements.

Hub is an independent documentation repository. Reading the platform introduction and architecture does not require downloading other components; select components according to the features you need to deploy.

iOS builds require compatible `coveragectl` tooling; see [Build and Metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md). If the selected version lacks public acquisition instructions, confirm tool availability through [LLVMCoverageKit Issues](https://github.com/cx-z/LLVMCoverageKit/issues) before proceeding.

## Route questions to the right component

| Question | Preferred repository or documentation |
| --- | --- |
| Platform introduction, architecture relationships, navigation links | CodeCoverageHub |
| Service startup, project registration, Cycle / Build / Run, report analysis | CodeCoverageServer |
| Android builds, collection queues, AAR, JaCoCo helper | JaCoCoCoverageKit; also consult the server Android documentation for protocol questions |
| iOS SDK dependencies, collection, uploads, metadata loading | LLVMCoverageKit |
| iOS prepare / register, Archive artifact coordination | [LLVMCoverageKit build coordination](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md); also consult CodeCoverageServer for interface questions |
| Missing MR annotations, extension permissions, DOM adaptation | GitLabCoverageExtension; check the server first when no report exists |

Source versions, dependency installation, device acceptance, and activation in a deployed service are separate states. Passing a verification stage does not imply that an SDK is published or deployed to your service.
