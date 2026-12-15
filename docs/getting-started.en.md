# Getting started

[中文](getting-started.md) | **English**

[Platform home](../README.md) · [Architecture](architecture.en.md) · [Repository navigation](repositories.en.md)

This guide covers the sequence from service deployment to viewing coverage results. iOS / LLVM and Android / JaCoCo can currently be integrated; no Go service integration flow is available yet. Replace placeholder paths and identifiers with your deployment values.

## Before your first trial

The current integration path requires source builds and manual configuration. First establish the following prerequisites; a component version in source, a Git tag and a published release are different things.

| Check | What you need before continuing |
| --- | --- |
| Registered application | A GitLab application repository that the server can read, a test MR and a reachable trusted-intranet server. The Hub/SDK repositories are not the application under test. |
| iOS build tooling | Compatible `coveragectl` plus Xcode. The public LLVM SDK repository does not include coveragectl or a download/install entry for it. If you do not already have the tool, confirm availability through [SDK Issues](https://github.com/cx-z/LLVMCoverageKit/issues) before attempting the iOS end-to-end flow. |
| Android build tooling | JDK 21, Gradle and Android SDK matching the documented toolchain, source-built AAR and helper, and matching server source. Follow [source build commands](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/README.md#build-runtime-and-helper-from-source). |
| Compatible revisions | Pin the component Git commits/tags you actually test. A server/helper source identity mismatch can disable Android analysis; do not mix an old installation with changed helper source. |

After integration, prove one complete path: install one registered test Build, execute a known changed line, upload a Run, and verify that the Web report and optional MR marker match that line. Save the component revisions and sanitized reproduction steps when reporting a failure. A health check, compilation or upload receipt alone does not prove this outcome.

## 1. Prepare components and environments

Use [Repositories and documentation](repositories.en.md) to select the required components and versions. The four components are not four libraries that every app must depend on. The host integrates its collection SDK, the server runs independently, and the GitLab extension is optional.

| Integration target | Requirements |
| --- | --- |
| Shared service | Server-supported Python / Git environment, readable application source repository, GitLab access configuration, separate runtime directory |
| iOS | Host-supported Xcode, LLVM SDK, compatible coveragectl; the current SDK targets iOS 15+ Swift hosts |
| Android | JDK / Gradle / AGP / Android SDK required by component documentation, separate runtime AAR, matching JaCoCo helper |
| MR presentation | Supported Chrome and GitLab diff pages, a server address reachable from the browser |

Check the README for your selected component version first. Android main-process Coverage Debug has explicit support limits; do not assume support for Release / R8, Native, multiple processes, or dynamic code. Build the Android AAR and helper as documented instead of assuming they are already available from a remote artifact repository.

## 2. Configure and start the server

In the CodeCoverageServer repository, follow the [deployment documentation](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/runtime_deployment.md):

1. Copy `config/server.example.json` to the machine-local `config/server.json` and set an absolute path for a separate runtime directory.
2. Copy the project registry example to the runtime directory and configure the real application repository, GitLab identity, and platform. This is not the SDK's GitHub URL.
3. Configure read-only GitLab queries, Git read credentials, and analysis dependencies. Android additionally requires an installed, configured JaCoCo helper / JDK; iOS requires the appropriate LLVM tools.
4. For the first deployment, create an administrator while the service is stopped as documented, then run `./start_coverage_server.sh`.
5. Open `/login/`, sign in, and enter `/cycles/`. Confirm that devices and browsers can reach the configured service address.

Server examples, account management, and runtime configuration can change between versions. See the [daily workflow](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/daily_workflow.md) and [project registration](https://github.com/cx-z/CodeCoverageServer/blob/main/docs/project_registry.md) for the full process.

A successful `/health` only shows that HTTP is reachable. It does not prove project registration, valid analysis dependencies, or an existing report. Across devices, `127.0.0.1` points to the accessing device itself, not the deployment machine's intranet address.

## 3. Create a test Cycle

Submit the GitLab MR URL for a registered application project in `/cycles/` and copy the returned `cycle_id`. Build tools use this Cycle to register subsequent Builds.

The server must be able to read the application source repository at fixed Git identities. The four infrastructure component repositories on GitHub are separate from the application repository under test.

## 4A. Integrate iOS / LLVM

Read [Getting Started](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/GettingStarted.md) and [Build and Metadata](https://github.com/cx-z/LLVMCoverageKit/blob/main/Documentation/BuildAndMetadata.md) first.

1. Add `https://github.com/cx-z/LLVMCoverageKit.git` and integrate the `CodeCoverageKit` product for your selected version; use `import CodeCoverageKit` in Swift.
2. Enable coverage mapping on the host's internal test configuration and add the startup call and Debug console entry. If Release must physically exclude the SDK, use an integration method that supports configuration isolation as described by the component.
3. Prepare compatible `coveragectl` tooling as described by the SDK build coordination documentation. If the selected version lacks public acquisition instructions, clarify availability and compatibility through [LLVMCoverageKit Issues](https://github.com/cx-z/LLVMCoverageKit/issues) before continuing with build registration.
4. Configure the host project and run `coveragectl prepare`. Archive using the generated metadata path, and inject metadata into the App Bundle through the host build phase.
5. Run `coveragectl register` with the same build context to register the fixed Archive artifacts. After exporting the IPA, verify its metadata as documented.
6. Install the registered Coverage Debug package, confirm Cycle / Build in the console, run tests, and upload explicitly.

Ordinary Debug / Release builds do not inject dynamic coverage metadata or upload credentials.

## 4B. Integrate Android / JaCoCo

Read the [build tools](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/build_tool/README.md), [runtime](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/runtime/README.md), and [helper](https://github.com/cx-z/JaCoCoCoverageKit/blob/main/helper/README.md) documentation first.

1. Prepare dependencies using the public JaCoCoCoverageKit build instructions and build its runtime AAR and helper with the required toolchain.
2. Register the Android application project in the actual service and configure the matching helper / JDK. Acceptance results from other isolated environments do not automatically appear in this service.
3. Create a private build context for a clean, fixed application source revision. Select the full Debug variant and provide Cycle and host identity configuration.
4. Follow `prepare → build → register` in the component documentation. The current command entry point is `coverage_android`; the opt-in Gradle exporter injects runtime and metadata during the build.
5. Install the registered, verified distribution APK and expose the SDK console through the host's Debug menu.
6. Run tests, check identity, pending data, and server address in the console, then upload explicitly.

Retrying registration with the same frozen artifacts is different from rebuilding. Changes to source or artifacts require a new build context. An APK in an ordinary build directory is not a verified distribution package.

## 5. View Web reports

After uploading, check the Cycle's analysis status and wait for a successful report. Server analysis is asynchronous; successful Run receipt does not imply a successful report.

Confirm that the report matches the expected project, Build, and source identity. Distinguish formal Build reports from current MR line presentation. New commits can change the diff; an old report alone does not prove applicability to the latest MR.

Current SDK startup and lifecycle collection primarily operate locally. Health checks, probes, and uploads are explicit network actions; routine testing requires actively uploading coverage data.

## 6. Optionally install the GitLab extension

1. Obtain a compatible version of [GitLabCoverageExtension](https://github.com/cx-z/GitLabCoverageExtension).
2. Open `chrome://extensions`, enable Developer mode, and load the directory containing `manifest.json`. Installing from source requires no additional packaging build.
3. Enter the server address in settings and grant access to the service and current GitLab origin when prompted.
4. Enable anonymous read-only report access on the server as required by the extension. GitLab credentials stay on the server; the extension needs no Token.
5. Open the latest diff of a supported MR and wait for identity validation and an applicable report.

The extension currently requires compatible API v1 / MR resolver schema 2 and has specific Chrome, GitLab HTTPS, and DOM support limits. See the [extension README](https://github.com/cx-z/GitLabCoverageExtension#readme). Matching the server and extension addresses does not automatically create projects, Cycles, Builds, or reports.

## Integration completion checks

- The application project is correctly registered, and the server can read its MR and fixed source objects.
- The relevant engine and tool dependencies are valid, beyond a reachable `/health` endpoint.
- The registered Build matches the test package, Cycle, and source revision.
- Testing produces valid Run receipt and successful analysis results.
- Web reports are available; when using the extension, the latest MR diff shows applicable line results.

Use [Repository navigation](repositories.en.md#route-questions-to-the-right-component) to find the responsible component when troubleshooting. Real configuration, Tokens, user data, and collected artifacts belong in the deployment's runtime / private build directories. Hub maintains publicly reusable instructions only.
