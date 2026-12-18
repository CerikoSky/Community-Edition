# AGENTS.md

## Repository overview

- PCL Community Edition is a cross-platform C# launcher built with .NET 10 and Avalonia 12.
- `PCL.Launcher/` is the executable UI and application entry point.
- `PCL.Launcher.Core/` contains launcher business logic.
- `PCL.Core/` is the platform-independent core library.
- `PCL.Core.UI/` provides Avalonia UI adapters and view models.
- `PCL.Platform/` contains platform-native implementations.
- `PCL.Localization/` contains localized Avalonia resources.
- `PCL.Core.SourceGenerators/` contains Roslyn source generators.
- `PCL.Core.Test/` contains the MSTest test suite.
- `PCL Community Edition.slnx` is the solution file.

## Working rules

- Preserve the architecture boundaries enforced by `PCL.Core.Test/ArchitectureTest.cs`:
  - Core and launcher-core code must not reference WPF.
  - Core must not reference Core.UI, Platform, or Avalonia.
  - Platform must not reference Core.UI or Avalonia.
  - Core.UI must not reference Platform.
- Keep platform-specific behavior in `PCL.Platform/` and UI behavior in `PCL.Core.UI/` or `PCL.Launcher/`.
- Keep shared, reusable logic in `PCL.Core/`; do not make the core depend on UI or native-platform assemblies.
- Prefer existing services, dependency injection, and project conventions over adding new abstractions.
- Do not add package references unless they are necessary. Check an existing package or project reference before introducing another dependency.
- Never commit credentials, API keys, signing identities, or machine-specific configuration.
- Preserve release-time secret injection controlled by `PCL_WRITE_SECRET` and the existing source-generator environment variables. Secret values must come from CI or the local environment, never from tracked source or generated metadata.
- Run commands from the repository root unless a script or project explicitly states otherwise.
- Avoid unrelated formatting changes and generated build output.

## Build and test

The repository requires .NET SDK 11.0.x in CI. For local development, use a compatible SDK capable of targeting `net10.0`.

Run the complete MSTest suite for the default platform:

```bash
dotnet test PCL.Core.Test/PCL.Core.Test.csproj -c CI -p:Platform=AnyCPU --nologo
```

Build the solution when a change may affect project references or cross-project compilation:

```bash
dotnet build "PCL Community Edition.slnx" -c CI -p:Platform=AnyCPU --nologo
```

CI builds publish and package one runtime identifier at a time. The local publish entry point is:

```bash
scripts/publish.sh <win-x64|win-arm64|linux-x64|linux-arm64|osx-x64|osx-arm64> <configuration> <output-root>
```

Use the smallest targeted test that covers the changed behavior. Add or update MSTest coverage in `PCL.Core.Test/` for behavior changes, and keep tests isolated from machine-specific state.

## C# and XAML conventions

- Follow the existing nullable and analyzer settings in `Directory.Build.props`.
- Keep nullable annotations enabled; handle nullability explicitly instead of suppressing warnings broadly.
- Use C# 15 features only where they improve an existing pattern and remain consistent with project conventions.
- Match the surrounding namespace, naming, and file organization. Existing private helper names often use an underscore prefix.
- Preserve `AvaloniaUseCompiledBindingsByDefault=true`; use compiled bindings and avoid weakening binding validation unless a clear existing pattern requires it.
- Keep UI control, style, and view AXAML markup in `PCL.Launcher/` or `PCL.Core.UI/`, matching the existing control, style, and view structure.
- Put localized dictionaries in `PCL.Localization/Languages/`; do not place language dictionaries under launcher or UI markup directories.
- Use `PCL.Core.Test/ArchitectureTest.cs` as an architectural guardrail; if a project reference change is necessary, update the tests and rationale rather than weakening the tests.

## Tests

- MSTest test classes normally use `[TestClass]` and `[TestMethod]`.
- Namespace and naming patterns should match adjacent tests.
- Use temporary directories for filesystem tests and clean up resources in async `DisposeAsync` paths.
- Use `TestContext.CancellationToken` for cancellable test work when the surrounding test pattern supports it.
- Do not assert implementation details when observable behavior is available.
- Prefer focused unit tests and regression tests for observable behavior and edge cases. Do not add smoke-only tests that merely start a component or repeatedly test framework behavior.
- Avoid tests with machine-specific assumptions, external network dependencies, nondeterministic timing, or no stable assertion. Use existing integration gates and platform-specific skip patterns instead.
- Integration tests may be gated or platform-dependent; inspect the existing gate and skip patterns before running or adding one.

## Source generation and assets

- `PCL.Core.SourceGenerators/` is an analyzer/project-reference project, not a normal runtime library.
- After changing source-generator inputs or generation behavior, build and test the solution because generated code and project assets can affect downstream projects.
- Resource files under `PCL.Launcher/Assets/` and `PCL.Launcher/Resources/` are often embedded or packaged as Avalonia resources. Update project includes only when the build or packaging convention requires it.

## Commits and pull requests

- Follow the repository's Angular-style commit convention documented in `CONTRIBUTING.md`; keep headers concise and at most 100 characters.
- A change submitted with generative AI must disclose its use in the PR. The PR template requires:
  - Usage level: Not used, Auxiliary, or Substantial.
  - Tool and model.
  - Purpose.
  - Scope.
  - Human review and verification.
- AI-assisted PR titles must append the model identifier, for example `[ModelName]`.
- For normal contributions to the upstream repository, target `dev`; for a task that explicitly requests changes on this repository's test integration branch, target `Test`.
- Include the PR summary, related issue, verification, AI disclosure, and checklist from `.github/PULL_REQUEST_TEMPLATE.md`.
