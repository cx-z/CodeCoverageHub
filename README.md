# CodeCoverageHub

**English** | [简体中文](README.zh-CN.md)

CodeCoverageHub is an open-source Runtime Code Coverage platform for iOS (LLVM) and Android (JaCoCo). It connects Code Coverage Collection during Real-device Testing and Manual QA Testing with centralized Code Coverage Analysis, Web reports, and GitLab Merge Request Coverage.

iOS uses LLVM Source-based Code Coverage; Android uses JaCoCo for Kotlin and Java Coverage Debug apps. Git changes define Incremental Code Coverage (Diff Coverage), with Line-level Code Coverage displayed in Web reports and verified MR diffs. Test execution can happen outside an IDE coverage session; SDKs save runtime evidence locally for explicit upload.

**A unified platform connecting coverage collection, analysis, and code review.**

CodeCoverageHub connects coverage data from test execution with Git changes. It presents line coverage in Web reports and GitLab Merge Requests so developers and testers can see whether changed code has been executed.

Repositories are organized by collection technology and component responsibility. iOS / LLVM and Android / JaCoCo pipelines are currently implemented; Go services and other environments are planned. **Go support is not implemented yet.** General naming does not imply support for every language or platform.

This repository provides platform documentation and navigation. The four components maintain their own source code, versions, and releases. Android currently targets internal main-process Coverage Debug builds. Implemented source pipelines do not imply remote AAR publication, compatibility with every host, or an activated deployment. Release / R8, Native, multiple processes, and dynamic code are unsupported; see the [Android README](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.md).

## Platform and component repositories

| Component | Repository | Responsibility and current scope |
| --- | --- | --- |
| Platform home | [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) | Platform introduction, architecture diagrams, component navigation, and integration guides |
| Shared server | [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) | Receives Builds / Runs, performs LLVM or JaCoCo analysis, maps Git changes, and stores and serves reports |
| GitLab browser extension | [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension) | Displays server-provided line coverage in GitLab MR diffs; shared by both mobile platforms |
| JaCoCo collection component | [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit) | Currently targets Android Coverage Debug: runtime collection, build tools, and an analysis helper |
| LLVM collection component | [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit) | Currently targets iOS: local SDK collection, persistence, and user-initiated uploads |

## What it does

- Links GitLab MRs, test Builds, and collected Runs into traceable test cycles.
- Collects and saves coverage on devices, uploads it on user request, and analyzes it asynchronously on the server.
- Analyzes each Build independently and inherits historical hits for unchanged code when sufficient evidence exists.
- Presents iOS and Android results through the same Web service and GitLab extension.
- Distinguishes covered, uncovered, not measurable, and unknown states so missing evidence is not mistaken for coverage.

Coverage indicates whether code executed; it does not prove correct business behavior. Current mobile support primarily targets internal test builds and trusted intranets. See the component documentation for exact limits.

## Architecture overview

```mermaid
flowchart LR
    Build["Build tools<br/>Pin source revision and register Build"]
    LLVM["LLVMCoverageKit<br/>Current: iOS / LLVM"]
    JaCoCo["JaCoCoCoverageKit<br/>Current: Android / JaCoCo"]
    Server["CodeCoverageServer<br/>Receive · Analyze · Store"]
    Web["Web reports"]
    Extension["GitLabCoverageExtension<br/>MR line coverage display"]
    GitLab["GitLab<br/>MR and Git revision identity"]

    Build -->|"Build identity and analysis artifacts"| Server
    LLVM -->|"User-initiated Run upload"| Server
    JaCoCo -->|"User-initiated Run upload"| Server
    Server --> Web
    Server -->|"Read-only report API"| Extension
    Server -->|"Read-only MR lookup"| GitLab
    GitLab -.->|"MR diff page"| Extension
```

See [Platform architecture](docs/architecture.en.md) for detailed data flows, responsibility boundaries, and principles for adding language support.

## Where to start

| Your goal | Entry point |
| --- | --- |
| Deploy or integrate the platform for the first time | [Getting started](docs/getting-started.en.md) |
| Understand how components work together | [Platform architecture](docs/architecture.en.md) |
| Find component repositories and public documentation | [Repositories and documentation](docs/repositories.en.md) |
| Report an issue or make changes across repositories | [Contributing](CONTRIBUTING.en.md) |
| Understand the platform with AI | [llms.txt](llms.txt): responsibilities, data flow, scope, and authoritative docs |
| Maintain the project with a coding agent | [AGENTS.en.md](AGENTS.en.md): reading routes and operating rules |

Start by deploying the server and registering the application project. Then integrate its collection component and optionally install the GitLab extension. Viewing Web reports does not require the extension.

## Versions and protocols

The four components release independently; their version numbers do not need to match. Choose compatible SDKs, build tools, analysis engines, and server versions. The GitLab extension also needs a compatible report protocol. Each component maintains its precise compatibility requirements; this repository does not duplicate interface fields or implementation details.

Platform home: [github.com/cx-z/CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub).
