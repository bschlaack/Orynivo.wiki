# Building from Source

## Requirements

- .NET 10 SDK
- Git
- FFmpeg/FFprobe for runtime media features
- Windows: Visual Studio C++ tools for the native cwASIO bridge

## Managed projects

```bash
dotnet build Orynivo.Core/Orynivo.Core.csproj
dotnet build Orynivo/Orynivo.csproj
dotnet build Orynivo.Server/Orynivo.Server.csproj
```

On Windows, `build.ps1` builds and tests the experimental native AirPlay 2
bridge and the vendored cwASIO bridge, then optionally builds the Steinberg
bridge when an ASIO SDK directory is supplied. Use
`-SkipAirPlay2Bridge` only when intentionally building without experimental
native AirPlay 2 support.

## Dependency pins

The solution targets **.NET 10 LTS** and the desktop uses **Avalonia 12.1.2** with
**SkiaSharp 3.119.4**, the line `Avalonia.Skia` 12.1.2 depends on. Dependabot
still ignores Avalonia **major** upgrades, because a future 13 line will have
breaking API changes; the triggers, migration steps, and required checks for each
held-back line are recorded in the repository's `DEPENDENCY-MIGRATION.md`.
`net8.0` and .NET 9 both reach end of support on 10 November 2026.

The desktop uses Avalonia's compiled bindings: every template and item-binding
scope carries an explicit `x:DataType`, so binding paths are checked at compile
time. The only reflection bindings left are the scopes bound to the nested
`ContentRow` row model.

## Tests

The managed unit tests run on any platform:

```bash
dotnet test Orynivo.Core.Tests/Orynivo.Core.Tests.csproj
dotnet test Orynivo.Tests/Orynivo.Tests.csproj
dotnet test Orynivo.Server.Tests/Orynivo.Server.Tests.csproj
```

`Orynivo.Core.Tests` covers the cross-platform core library, `Orynivo.Tests`
covers pure desktop helpers that do not need a running Avalonia UI, and
`Orynivo.Server.Tests` covers server middleware without starting the web host.
Every database test creates its own temporary library, so the suite is safe to
run in parallel and never touches your real library data.

`scripts/verify-all.ps1` runs the same checks as CI in one command: the managed
builds with `--warnaserror`, all three test projects, and both parity scripts. It
stops at the first failure and prints a compact summary.

```bash
pwsh -NoProfile -File scripts/verify-all.ps1
```

## Linux desktop publish

```bash
dotnet restore Orynivo/Orynivo.csproj --runtime linux-x64
dotnet publish Orynivo/Orynivo.csproj -c Release -r linux-x64 \
  --self-contained true --no-restore
```

## macOS desktop publish

Replace the runtime with `osx-arm64` or `osx-x64`:

```bash
dotnet restore Orynivo/Orynivo.csproj --runtime osx-arm64
dotnet publish Orynivo/Orynivo.csproj -c Release -r osx-arm64 \
  --self-contained true --no-restore
```

Tagged release workflows assemble platform packages and publish them to a draft
GitHub Release. The signed-manifest workflow refuses to sign incomplete asset
sets.

See the repository `AGENTS.md` files before making architectural changes.
