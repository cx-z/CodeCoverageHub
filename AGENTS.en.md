# CodeCoverageHub AI navigation

[中文](AGENTS.md) | **English**

This is the public introduction and navigation repository for [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub). It forms the platform together with four source components and does not provide a runtime implementation itself.

## Reading order

1. Read [README.en.md](README.en.md) first to understand current support and the four component relationships.
2. For architecture, read [docs/architecture.en.md](docs/architecture.en.md); for integration, read [docs/getting-started.en.md](docs/getting-started.en.md).
3. Use [docs/repositories.en.md](docs/repositories.en.md) to enter the responsible component's public README, knowledge base, and AI maintenance instructions, if available.
4. Read relevant code only after routing documentation identifies it. Do not scan all four source repositories globally.

## Component routing

| Question | Entry point |
| --- | --- |
| Platform introduction, repository relationships, navigation | This repository's README and docs |
| APIs, Cycle / Build / Run, analysis, storage, Web | [CodeCoverageServer knowledge entry](https://github.com/cx-z/CodeCoverageServer/blob/main/knowledge/README.md) |
| Android builds, runtime, helper | [JaCoCoCoverageKit README](https://github.com/cx-z/JaCoCoCoverageKit#readme), then the relevant build_tool / runtime / helper README |
| iOS SDK integration, collection, uploads | [LLVMCoverageKit Documentation](https://github.com/cx-z/LLVMCoverageKit/tree/main/Documentation), selecting only the relevant topic |
| iOS prepare / register tooling | [LLVMCoverageKit build coordination](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md); clarify missing tool acquisition instructions through [SDK Issues](https://github.com/cx-z/LLVMCoverageKit/issues) |
| GitLab pages and browser extension | [GitLabCoverageExtension README](https://github.com/cx-z/GitLabCoverageExtension#readme) and its `docs/dom-validation.md` |

Readers should be able to understand platform relationships by browsing this repository and its public links. Use full GitHub URLs for navigation across repositories and follow public component documentation for integration steps.

## Maintenance rules

- Current implementations are iOS / LLVM and Android / JaCoCo. Go is a future direction; do not describe it as supported.
- Use SDK product names, APIs, and protocol fields documented by the corresponding public component.
- Hub maintains the overview across components. Component repositories own authoritative interface and implementation documentation; code is the final source of implementation truth.
- Before changing contracts across components, read server invariants and relevant component documentation. Update the authoritative documentation and affected Hub overviews.
- Do not add runtime configuration, credentials, databases, device identifiers, collected files, internal logs, or one-off verification records to Hub.
- Each Hub document has a Chinese `.md` and an English `.en.md` at the same location. The language switch links the matching pages; body content and internal Hub navigation stay in the selected language. Update both versions together, including diagrams and section links.
- Do not copy component source into Hub, automatically introduce submodules, or expand documentation navigation work into component implementation changes.

Public documentation must depend only on files in this repository and accessible external references. If a tool lacks public acquisition instructions, link to the relevant component issue tracker to clarify the integration prerequisite.

- Anchor source assets and relative tool configuration to their owning Git repository root, independent of cwd or a shared parent directory name; see the path conventions in CONTRIBUTING.en.md.
