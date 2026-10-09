# Docker

The image `draknodd/remuxforge` runs the RemuxForge WebUI with every helper tool already installed: MKVToolNix, MediaInfo and an FFmpeg 9 GPL build. It also sets a UTF-8 locale and contains the Vulkan loader with the Mesa drivers. It is built for x64 hosts.

The image starts the WebUI on port `5000` and keeps its data in `/data`. For a first quick start, the single command in [Deploy](Deploy#6-docker) is enough. This page covers Compose, file ownership and graphics-card acceleration.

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

## GPU acceleration for analysis

Two independent settings in **Settings ▸ Advanced settings ▸ Analysis** use the graphics card:

| Setting | What runs on the GPU |
|---|---|
| **Hardware acceleration** with a **Hardware backend** | FFmpeg video decoding while analyzing |
| **Vision backend** set to Vulkan | Picture matching for Automatic sync, Edit alignment and speed correction |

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

## Checking the image

```bash
docker exec remuxforge mkvmerge --version
docker exec remuxforge ffmpeg -version
docker exec remuxforge mediainfo --version
```

Then open **Settings ▸ Tool paths** in RemuxForge: every tool shows `[OK]`.

## Updating

```bash
docker compose pull
docker compose up -d
```

Settings and presets live in the `/data` volume and carry over to the new container.

## Next

- [Quick start](Quick-Start)
- [Settings](Settings): tool paths, advanced settings and the data folder
- [Troubleshooting](Troubleshooting#docker)
