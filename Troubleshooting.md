# Troubleshooting

## Tool Not Found

Check that external tools are installed and visible from `PATH`:

```bash
mkvmerge --version
mkvextract --version
ffmpeg -version
ffprobe -version
mediainfo --Version
```

In the WebUI, set explicit paths under:

```text
Settings > Tool paths
```

## Docker Cannot Access Files

Check:

- volume paths exist on the host;
- mounted folders are read/write where needed;
- the `user` in Docker Compose matches a host user with access;
- media paths used in the WebUI are container paths, not host paths.

Example:

```yaml
user: "1000:1000"
volumes:
  - /host/media:/media:rw
```

Inside the WebUI, use `/media`, not `/host/media`.

## Frame-Sync Fails

Frame-sync expects the same edit with a constant delay.

Use Deep Analysis instead when:

- openings or endings differ;
- scenes are missing or added;
- the delay changes during the file;
- the two releases have different cuts.

If the visible area differs, try manual analysis crop:

```bash
--analysis-crop-source-px L:R:T:B
--analysis-crop-lang-px L:R:T:B
```

## Speed Correction Does Nothing

`--speed-correction auto` only runs on reliable CFR metadata. It fails safe on VFR.

For VFR or ambiguous metadata, use:

```bash
--speed-correction manual --stretch-factor 25025/24000
```

## Deep Analysis Needs Audio Format

If Deep Analysis creates cut/insert operations on imported audio, RemuxForge must render a new audio track.

Add:

```bash
--audio-format flac --audio-scope lang
```

or another supported output format.

## Split Boundary Is Not on a Keyframe

Default split is frame-perfect. If the start point is not a keyframe, RemuxForge re-encodes only the initial GOP of the segment.

If you prefer no boundary re-encode and can accept keyframe-aligned cuts, use:

```bash
--snap before
--snap after
--snap nearest
```

## Output File Already Exists

Split skips existing output unless `--force` is set:

```bash
--force
```

For remux, choose a clean destination folder or use `--overwrite` when source replacement is intended.

## Check Before Running

Use dry run:

```bash
-n
```

This is useful before large batches or destructive output choices.

