# Contributing

[中文](CONTRIBUTING.md) | **English**

CodeCoverageHub consists of one platform entry point and four independent component repositories. Submit issues and changes to the repository responsible for that area; see [Repository navigation](docs/repositories.en.md).

## Where to report issues

Submit platform introduction, architecture relationship, integration sequence, and navigation fixes here. Submit runtime collection, build tooling, server analysis, and extension presentation issues to their component. If ownership is unclear, start with a Hub issue describing expected and actual behavior.

Include component versions, relevant protocol or tool versions, publicly shareable reproduction steps, and sanitized errors. Do not attach real Tokens, private application source, device identifiers, production page dumps, or complete runtime directories.

## Changes across repositories

1. Identify the component that owns the interface or behavior's source of truth.
2. Check interface, build identity, analysis semantics, or lifecycle constraints before changing affected components.
3. Link related Issues / PRs and explain dependencies, compatibility, and deployment order.
4. Update each component's authoritative documentation. Update Hub when responsibilities, paths, or integration sequences change.

The four components have independent versions; their version numbers need not match. Update Hub navigation links when component documentation locations change.

## Maintaining Hub documentation

- Use relative links within Hub and full GitHub URLs for other repositories.
- Documentation must depend only on repository files and publicly accessible references. When an integration tool lacks public acquisition instructions, link to the relevant component issue tracker to clarify the prerequisite.
- Use English `README.md` as the default root README and `README.zh-CN.md` for Simplified Chinese. Other bilingual documents keep Chinese `.md` and English `.en.md`; `llms.txt` remains a single English index. Keep language switches, body content, diagrams, and internal navigation aligned with the selected language, and update both versions together.
- Use GitHub-supported Mermaid diagrams and distinguish current capabilities from future directions.
- Use generic placeholders in examples, without personal machine paths, internal project configuration, or real credentials.
- Before submitting, check Markdown links, Mermaid structure, and `git diff --check`.
- Component licenses and third-party dependency terms are defined by the license files in their respective repositories.

## Repository path conventions

Anchor local source assets and relative tool configuration to their owning Git repository root, independent of the caller's cwd or the platform parent directory name. Each repository locates its own root. Configure external repositories, runtime data and tools, retaining explicit absolute overrides; system paths, device sandboxes and URLs keep their own semantics. Store references within runtime data relative to its data root while preserving historical integrity checks. Restart processes after moving a checkout and verify reports and relocation compatibility.

## Shared platform identity

Component READMEs can begin with the following statement and link back to Hub and the other components:

> This project is part of [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub). CodeCoverageHub connects coverage collection, analysis, and code review. This repository's responsibilities are described below.

Use the `codecoveragehub` and `code-coverage` Topics and point each repository's About Website to the platform home. GitHub metadata must be configured separately in each repository; changing this file does not apply those settings automatically.
