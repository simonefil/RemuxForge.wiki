# Development

## Requirements

Requires .NET 10 SDK.

The WebUI build also requires LibMan restore for client-side libraries.

## Build

CLI:

```bash
dotnet build RemuxForge.Cli -c Release
```

WebUI:

```bash
cd RemuxForge.Web
libman restore
cd ..
dotnet build RemuxForge.Web -c Release
```

Docker image:

```bash
docker build -t remuxforge .
```

## Publish CLI

```bash
dotnet publish RemuxForge.Cli -c Release -r win-x64 --self-contained true
dotnet publish RemuxForge.Cli -c Release -r linux-x64 --self-contained true
dotnet publish RemuxForge.Cli -c Release -r linux-arm64 --self-contained true
dotnet publish RemuxForge.Cli -c Release -r osx-x64 --self-contained true
dotnet publish RemuxForge.Cli -c Release -r osx-arm64 --self-contained true
```

## Publish WebUI

```bash
dotnet publish RemuxForge.Web -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -p:EnableCompressionInSingleFile=true
dotnet publish RemuxForge.Web -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -p:EnableCompressionInSingleFile=true
dotnet publish RemuxForge.Web -c Release -r linux-arm64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -p:EnableCompressionInSingleFile=true
dotnet publish RemuxForge.Web -c Release -r osx-x64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -p:EnableCompressionInSingleFile=true
dotnet publish RemuxForge.Web -c Release -r osx-arm64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -p:EnableCompressionInSingleFile=true
```

## Contributing

- Open an issue for bugs and behavior changes.
- Include reproducible commands, platform, tool versions and relevant MediaInfo/ffmpeg output.
- Keep pull requests focused.
- Do not include copyrighted media samples.
- Run the relevant build or test command before submitting.

## LLM Usage Notice

LLM-based assistance has been used during development for README/wiki documentation, WebUI design refinement and broad refactor support when needed.

