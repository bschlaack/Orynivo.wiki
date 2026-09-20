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

A few dependency lines are held back deliberately: Avalonia 12 has breaking API
changes, `Avalonia.Controls.DataGrid` is in upstream maintenance mode with no
release beyond 11.3.13, and SkiaSharp
stays on the 2.88 line that `Avalonia.Skia` 11.3 depends on. The triggers,
migration steps, and required checks are recorded in the repository's
`DEPENDENCY-MIGRATION.md`, and Dependabot ignores exactly those major upgrades.
The solution itself already targets **.NET 10 LTS**; `net8.0` and .NET 9 both
reach end of support on 10 November 2026.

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
