# Installation

## External Requirements

Install these tools or use the Docker image where they are preinstalled:

| Tool | Commands used by RemuxForge |
|------|-----------------------------|
| MKVToolNix | `mkvmerge`, `mkvextract`, `mkvpropedit` |
| ffmpeg | `ffmpeg`, `ffprobe` |
| MediaInfo CLI | `mediainfo` |

On Linux, the system locale must be UTF-8.

Tool paths are auto-detected from `PATH`. They can also be set in the WebUI under **Settings > Tool paths**.

## Supported Builds

| Platform | Architectures |
|----------|---------------|
| Windows | x64 |
| Linux | x64, ARM64 |
| macOS | x64, ARM64 |
| Docker | x64 |

## CLI Archive

Download the CLI archive for your platform from the [releases page](https://github.com/simonefil/RemuxForge/releases), extract it and run:

Windows:

```bash
RemuxForge.Cli.exe --help
```

Linux/macOS:

```bash
chmod +x RemuxForge.Cli
./RemuxForge.Cli --help
```

Launching without parameters shows the built-in help.

## WebUI Archive

Download the WebUI archive for your platform, extract it and run:

Windows:

```bash
RemuxForge.Web.exe
```

Linux/macOS:

```bash
chmod +x RemuxForge.Web
./RemuxForge.Web
```

Open:

```text
http://localhost:5000
```

Change the port with:

```bash
REMUXFORGE_PORT=5050 RemuxForge.Web
```

or:

```bash
RemuxForge.Web --port 5050
```

## Data Directory

RemuxForge stores persistent data in `.remux-forge`.

Default location:

- executable directory for desktop builds;
- `/data` in the Docker examples.

Override with:

```bash
REMUXFORGE_DATA_DIR=/path/to/data
```

See [Configuration](Configuration) for the configuration file layout.

