# Docker

Two images run RemuxForge with every helper tool already installed: MKVToolNix, MediaInfo and an FFmpeg 9 GPL build. Both set a UTF-8 locale and contain the Vulkan loader with the Mesa drivers and the Intel VA-API driver. They are built for x64 hosts and published with the same version tags.

| Image | Runs |
|---|---|
| `draknodd/remuxforge` | The WebUI, on port `5000` |
| `draknodd/remuxforge-cli` | The [CLI](CLI), one job per container; see [CLI image](#cli-image) |

Both keep their data in `/data`. For a first quick start, the single command in [Deploy](Deploy#6-docker) is enough. This page covers Compose, file ownership, notifications, graphics-card acceleration and the CLI image.

## Docker Compose

```yaml
services:
  remuxforge:
    image: draknodd/remuxforge:latest
    container_name: remuxforge
    restart: unless-stopped
    user: "1000:1000"
    ports:
      - "5000:5000"
    environment:
      - REMUXFORGE_PORT=5000
      - REMUXFORGE_DATA_DIR=/data
    volumes:
      - /path/to/config:/data:rw
      - /path/to/media:/media:rw
```

Start it with `docker compose up -d` and open `http://<host>:5000`.

To publish the WebUI on another host port, change only the left side of the mapping, for example `"8080:5000"`.

## Paths inside the container

Every path you choose in RemuxForge lives **inside the container**. With the mount `/mnt/tank/media:/media`:

| On the host | In RemuxForge |
|---|---|
| `/mnt/tank/media/Show.ENG` | `/media/Show.ENG` |
| `/mnt/tank/media/Show.ITA` | `/media/Show.ITA` |
| `/mnt/tank/media/out` | `/media/out` |

The **Browse** button in every path field lists exactly what the container sees, so it is the quickest way to pick the right folder.

Mount the folders you read from and the folders you write to. One parent mount, such as `/mnt/tank:/media`, covers source, destination and output folders together and lets RemuxForge move files between them quickly.

## File ownership and permissions

The `user:` line runs RemuxForge with your own user and group ID, so the files it creates belong to you. Find your IDs with:

```bash
id -u
id -g
```

That user needs read and write access to every mounted folder, `/data` included, because RemuxForge saves its settings there on first start:

```bash
sudo chown -R 1000:1000 /path/to/config
```

**Overwrite source** in Remux and **Overwrite** in Metadata write into the media folder, so mount it with `:rw` to use them. A `:ro` mount keeps the originals read-only, and RemuxForge then writes its results into a separate writable folder.

## Environment variables

The image sets `REMUXFORGE_PORT=5000` and `REMUXFORGE_DATA_DIR=/data`, and leaves `REMUXFORGE_LOG_FILE` unset. Every variable is described in [CLI](CLI#environment-variables).

Point `REMUXFORGE_LOG_FILE` into a mounted folder, for example `/data/remuxforge.log`, to keep the log across restarts.

## Notifications with Apprise

[Notifications](Settings#notifications) go through an [Apprise API](https://github.com/caronc/apprise-api) server. The official image `caronc/apprise` runs it in the same Compose file:

```yaml
services:
  remuxforge:
    image: draknodd/remuxforge:latest
    # ... as in Docker Compose above

  apprise:
    image: caronc/apprise:latest
    container_name: apprise
    restart: unless-stopped
    user: "1000:1000"
    ports:
      - "8000:8000"
    volumes:
      - /path/to/apprise:/config
```

`/config` keeps the Apprise configurations. Open `http://<host>:8000`, create a configuration with a key, for example `remuxforge`, and add the URLs of the services to notify, without tags.

In RemuxForge, **Settings ▸ Notifications ▸ Apprise URL** is `http://apprise:8000/notify/<key>`, for example `http://apprise:8000/notify/remuxforge`: inside the Compose network the container name `apprise` reaches the server. The `ports:` mapping serves only the Apprise web page from other devices.

## GPU acceleration for analysis

Two independent settings in **Settings ▸ Advanced settings ▸ Analysis** use the graphics card:

| Setting | What runs on the GPU |
|---|---|
| **Hardware acceleration** with a **Hardware backend** | FFmpeg video decoding while analyzing |
| **Vision backend** set to Vulkan | Picture matching for Automatic sync |

Both start disabled. Each one tests the graphics card when you turn it on and stays enabled only when the test succeeds. Video encoding profiles use the software encoders.

The host has to hand the GPU to the container:

**NVIDIA**, with the NVIDIA Container Toolkit installed on the host:

```yaml
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    environment:
      - NVIDIA_DRIVER_CAPABILITIES=compute,utility,video,graphics
```

or, with `docker run`, `--gpus all -e NVIDIA_DRIVER_CAPABILITIES=compute,utility,video,graphics`. The `graphics` capability enables Vulkan, `video` enables hardware decoding.

**Intel and AMD**: pass the render device:

```yaml
    devices:
      - /dev/dri:/dev/dri
```

or `--device /dev/dri:/dev/dri` with `docker run`.

Then open **Settings ▸ Advanced settings** and enable the options you want. GPU passthrough applies to Docker Engine on a Linux host. On a Mac, the native WebUI or Desktop app uses the Mac's own graphics support; see [Settings](Settings#advanced-settings).

## CLI image

`draknodd/remuxforge-cli` runs one CLI command and exits. Everything after the image name is passed to the CLI, with the options described in [CLI](CLI):

```bash
docker run --rm --user 1000:1000 \
  -v /path/to/config:/data \
  -v /path/to/media:/media \
  draknodd/remuxforge-cli --mode remux -s /media/Show.ENG -l /media/Show.ITA -t ita \
  -d /media/out -da --constant-delay-first --audio-format flac
```

Without arguments, `docker run --rm draknodd/remuxforge-cli` prints the help.

- **`/data`** works as in the WebUI image: the CLI creates `.remux-forge` there with its settings and temporary files. With `--user`, the volume is required and must be writable by that user, because the CLI writes its settings before anything else, even for `--help`.
- **Shared settings:** mount the same config folder as the WebUI container to reuse its encoding profiles, audio defaults and advanced settings. Both images install the tools in the same paths.
- **Paths** in the command are paths inside the container, as in [Paths inside the container](#paths-inside-the-container). A Metadata `--preset` file must be in a mounted folder too.
- **Stopping a job:** `Ctrl+C` in a container started with `-it`, or `docker stop`, stops the job and removes its partial results and temporary files. Docker allows 10 seconds before it kills the container; give a longer job time to clean up with `--stop-timeout`, for example `docker run --rm --stop-timeout 60 ...`.
- **GPU:** pass the graphics card with the same flags as the WebUI (`--gpus all -e NVIDIA_DRIVER_CAPABILITIES=compute,utility,video,graphics`, or `--device /dev/dri:/dev/dri`). The CLI has no options for the vision backend and hardware acceleration: it reads them from `appsettings.json`, set from the WebUI on a shared `/data` or by hand as `Advanced.VisionBackend` (`cpu` or `vulkan`), `Advanced.Ffmpeg.HardwareAcceleration` and `Advanced.Ffmpeg.HardwareAccelerationMethod`.

## Checking the image

```bash
docker exec remuxforge mkvmerge --version
docker exec remuxforge ffmpeg -version
docker exec remuxforge mediainfo --version
```

Then open **Settings ▸ Tool paths** in RemuxForge: every tool shows `[OK]`.

For the CLI image:

```bash
docker run --rm --entrypoint sh draknodd/remuxforge-cli -c 'mkvmerge --version; ffmpeg -version; mediainfo --version'
```

## Updating

```bash
docker compose pull
docker compose up -d
```

For the CLI image, `docker pull draknodd/remuxforge-cli`. Settings and presets live in the `/data` volume and carry over to the new container.

## Next

- [Quick start](Quick-Start)
- [Settings](Settings): tool paths, advanced settings and the data folder
- [Troubleshooting](Troubleshooting#docker)
