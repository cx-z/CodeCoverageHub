# Platform architecture

[中文](architecture.md) | **English**

[Platform home](../README.md) · [Getting started](getting-started.en.md) · [Component navigation](repositories.en.md)

## Platform purpose

CodeCoverageHub organizes coverage collection, build identity, analysis, and presentation. The current mobile pipelines use GitLab MR test cycles: register an application project, create a Cycle, build and register a Build, run tests and upload Runs, then inspect coverage for the current changes.

Current implementations cover iOS / LLVM and Android / JaCoCo. Go service integration is a future direction; this document does not define a Go collection protocol or deployment design that has not been implemented.

Android currently targets internal main-process Coverage Debug (primarily Kotlin, also Java). Release / R8, Native, multiple processes, and dynamic code are unsupported. Source implementation, AAR distribution, dependency installation, actual deployment, and device/resource acceptance are separate states; see [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.md) for exact limits.

## Components and data flow

```mermaid
flowchart TB
    subgraph Packaging["Build environment"]
        Host["Application source and pinned Git snapshot"]
        IOSBuild["iOS: coveragectl + Xcode<br/>prepare → Archive → register"]
        AndroidBuild["Android: build tools + Gradle<br/>prepare → build → register"]
        Host --> IOSBuild
        Host --> AndroidBuild
    end

    subgraph Runtime["Current collection environments"]
        IOS["LLVMCoverageKit<br/>Local iOS profiles"]
        Android["JaCoCoCoverageKit<br/>Local Android exec data"]
    end

    subgraph Backend["CodeCoverageServer"]
        API["Project registration · Cycle / Build / Run APIs"]
        Storage["Persistence and analysis scheduling"]
        LLVM["LLVM analysis pipeline"]
        JaCoCo["JaCoCo analysis pipeline"]
        Report["Build reports and MR line projections"]
        API --> Storage
        Storage --> LLVM
        Storage --> JaCoCo
        LLVM --> Report
        JaCoCo --> Report
    end

    IOSBuild -->|"Identity and analysis artifacts"| API
    AndroidBuild -->|"Identity and analysis artifacts"| API
    IOS -->|"User-initiated Run upload"| API
    Android -->|"User-initiated Run upload"| API
    Report --> Web["Cycle Web / Report pages"]
    Report --> Extension["GitLabCoverageExtension"]
    API -->|"Read-only MR lookup"| GitLab["GitLab"]
    GitLab -.->|"Page diff identity"| Extension
```

The build tools coordinate identity and artifacts; Xcode / Gradle perform the actual builds. See [LLVMCoverageKit documentation](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md) for iOS build coordination and [JaCoCoCoverageKit documentation](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md) for Android builds.

## Core objects

| Object | Meaning |
| --- | --- |
| Project | A registered application project defining its platform, source repository, and GitLab identity |
| Cycle | A test cycle currently initiated from an MR of a registered project |
| Build | A test build bound to a fixed source revision, build identity, and analysis artifacts |
| Run | A coverage upload object belonging to a particular Cycle / Build |

SDKs submit execution evidence. The server validates identity, selects a trusted analysis engine, and produces results. The Web UI and extension display the server's conclusions.

## Responsibilities and boundaries

| Part | Responsibility | Boundary |
| --- | --- | --- |
| Hub | Platform introduction, architecture, integration paths, and navigation across repositories | Does not store component source code or runtime data |
| Build tools | Pin Git identity, export analysis materials, inject restricted metadata, and register Builds | Do not bind new build artifacts to an old Build identity |
| Collection SDKs | Local collection, persistence, and user-initiated uploads | Do not calculate MR diffs or inheritance across Builds |
| Server | Validation, storage, scheduling, platform analysis, reports, and MR projections | Does not treat a passing health check as proof of application integration |
| GitLab extension | Validate applicability to the page and render server results | Does not calculate coverage or write to GitLab |

Host apps depend on their SDK. The server and browser extension are outside the host app's dependency graph. See [Public documentation navigation](repositories.en.md) for component build dependencies, tool installation, and compatibility requirements.

## Analysis and presentation principles

- **Build isolation**: raw profile / exec merging and analysis stay within one Build. Inheritance across Builds requires provable source, compiler structure, and mapping evidence.
- **Engine dispatch**: LLVM and JaCoCo use separate pipelines. Missing valid analysis dependencies must produce explicit unavailability instead of falling back to an unsuitable engine.
- **Report identity**: formal Build reports and current MR line projections have different comparison contexts. Old Build line numbers cannot be applied directly to a new diff.
- **Evidence states**: covered, uncovered, not measurable, and unknown are distinct. Missing input or failed validation cannot create coverage hits.
- **Shared mobile platform**: iOS and Android use the same service, Cycle pages, and browser extension. Each still requires project registration and real Build / Run receipt.

Exact interfaces, validation rules, and coverage calculations are owned by the [server documentation](https://github.com/cx-z/CodeCoverageServer/tree/main/docs) and the relevant analysis component.

## Current deployment scope and future extensions

The platform currently targets internal testing on trusted intranets. The iOS pipeline requires a compatible Xcode / LLVM environment. Android requires a compatible JDK, build tools, and an installed JaCoCo helper. SDK publication, dependency installation, and activation in an actual service are separate steps; cloning source does not complete deployment.

Go service support is a future direction. Before deciding which platform capabilities to reuse, integration must establish collection timing, build and source identity, coverage format, process lifecycle, and analysis semantics. The mobile interaction of tapping an upload button is not an established requirement for Go services.

## Documentation sources of truth

- Platform relationships and public integration navigation: this Hub.
- HTTP / Build / Run / report contracts: server `docs/`; engineering reading routes: server `knowledge/README.md`.
- SDK integration and runtime behavior: each Kit's README, Documentation, or runtime documentation.
- MR page adaptation and extension compatibility: the extension README and `docs/dom-validation.md`.

When a component implementation conflicts with this document, first verify the relevant component documentation and code, then update the appropriate documentation. Hub maintains an overview across repositories without duplicating full interface definitions.
