# CodeCoverageHub

**English** | [简体中文](README.zh-CN.md)

CodeCoverageHub is an open-source runtime code coverage platform for iOS (LLVM) and Android (JaCoCo). It connects coverage collected during real-device and manual QA testing with centralized analysis, Web reports, and GitLab merge request line coverage.

iOS uses LLVM Source-based Code Coverage; Android uses JaCoCo for Kotlin and Java Coverage Debug apps. The SDKs persist execution evidence outside an IDE coverage session for explicit upload. Git changes define incremental code coverage (diff coverage); the server verifies the evidence used for line-level reports.

This repository is the documentation and navigation hub. Four independent component repositories own the implementation. Android currently targets internal main-process Coverage Debug builds; Release / R8, Native, multiple processes and dynamic code are unsupported. Source availability does not imply a published AAR, compatibility with every host or an activated deployment. See the [Android README](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.md) for exact limits. **Go support is planned and not implemented.**

Before building a test package, check the [first-trial prerequisites](docs/getting-started.en.md#before-your-first-trial), including the separate iOS build tool and Android source-built analysis dependencies.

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

## License

Original content in this repository is licensed under the [Apache License 2.0](LICENSE). Third-party dependencies and derived components retain their own licenses and notices; this license does not replace those terms.
