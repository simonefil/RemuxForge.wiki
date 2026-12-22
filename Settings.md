# Settings

The **Settings** menu holds the options that apply to every job. In the Remux card it shows **Tool paths**, **AI**, **TVDB and TMDB**, **Notifications**, **Audio**, **Advanced settings** and **Encoding profiles**; on the home screen and in the other cards it shows **Tool paths**, **AI**, **TVDB and TMDB** and **Notifications**. The settings are shared by all cards, so a change made in one card applies everywhere.

**Theme** and **Language** have their own menus in the menu bar.

## Tool paths

![Tool paths](images/deploy-tool-paths.png)

**Tool Paths** lists the helper programs RemuxForge uses, with the status of each one: mkvmerge, mkvextract, mkvpropedit, ffmpeg, ffprobe and mediainfo. RemuxForge finds them by itself at start-up, in the usual install folders and in the system `PATH`. Type a path, or use the folder button, to choose a specific copy.

| Status | Meaning |
|---|---|
| `[OK]` | Found and ready. |
| `[NOT FOUND]` | Not found: install the tool or enter its path. |
| `[CLI NOT FOUND]` | MediaInfo: the program found is the graphical version; RemuxForge needs the command-line one. |
| `[ERROR]` | The download of ffmpeg did not complete. |

When ffmpeg is missing, **[ Download ]** fetches a build for Windows or Linux and sets its path. On macOS, install it with Homebrew (`brew install ffmpeg-full`), as described in [Deploy](Deploy).

**temp** is the folder for intermediate files. Audio processing and Deep Analysis write large files there, and Remux, Split and Join parts write there the temporary MKV copy of each MP4, AVI or M2TS source they read, so a fast disk with plenty of free space speeds them up. By default it is the `temp` folder inside the data folder.

**OK** checks the paths and saves them.

## AI

![AI settings](images/settings-ai.png)

**AI settings** connects RemuxForge to OpenAI for [Create preset with AI](Metadata-AI-Preset) in the Metadata card and for [AI subtitle translation](Subtitle-Translation).

| Field | What it does |
|---|---|
| **Status** | **Not configured**, **API key configured**, or **ChatGPT account connected** with the account name. |
| **ChatGPT** | **Connect ChatGPT account** opens the OpenAI sign-in page; requests then count against your ChatGPT plan. **Disconnect** removes the connection. |
| **API key** | An OpenAI API key, as an alternative to the account; requests then count against the key's credit. **Save** stores it, **Remove** deletes it. |

The models are chosen where they are used: **Model**, **Reasoning** and **Max rounds** in the first step of [Create preset with AI](Metadata-AI-Preset#1-request), and one model per phase in the **Models** window of [AI subtitle translation](Subtitle-Translation#models).

Every time you connect an account or save a key, RemuxForge shows **AI features and costs**: the data each AI feature sends to OpenAI ([presets](Metadata-AI-Preset#what-is-sent-to-openai) and [subtitle translation](Subtitle-Translation#what-is-sent-to-openai)), a warning that every request counts against your ChatGPT plan or your API key credit and that a translation can cost a lot, and the advice to set a spending limit on an API key. **Accept** goes on with the connection or the save; **Cancel** leaves the settings as they were.

When the browser runs on a different device from RemuxForge, for example with RemuxForge in Docker on a server, the sign-in page cannot return to it by itself. After signing in, copy the address of the page that fails to load (it starts with `http://127.0.0.1:`) into **Address after login** and press **Complete**.

The credentials, the model, the reasoning level and **Max rounds** of the preset wizard are saved as plain text in `ai-credentials.json` in the data folder. On macOS and Linux only your user can read the file.

## TVDB and TMDB

![TVDB and TMDB settings](images/settings-tvdb-tmdb.png)

**TVDB and TMDB** holds the API keys used by [Match with TVDB / TMDB](Metadata-TVDB-TMDB) and by the TVDB / TMDB method of [Rename](Bulk-Rename#tvdb--tmdb). RemuxForge has no keys of its own: each user enters theirs.

| Field | What it does |
|---|---|
| **TheTVDB mode:** | How TheTVDB is read. It offers **API**. |
| **TheTVDB API key:** | Your TheTVDB API key. |
| **TMDB API key:** | Your TMDB API key, or the API Read Access Token shown in the same API settings of your account. |
| **Default language:** | The language the search starts with. It starts as the interface language. |

A saved key shows "Saved: type a new one to replace it". **Remove** empties the key, and **Save** stores the change; **Cancel** leaves the settings as they were.

### Getting the keys

Both keys are free, with attribution, which RemuxForge shows in **Help ▸ Info**: TheTVDB for projects with less than $50,000 of yearly revenue, TMDB for non-commercial use.

- **TheTVDB**: sign in to [thetvdb.com](https://thetvdb.com), creating an account if you have none, then fill in the form at [thetvdb.com/api-information/signup](https://thetvdb.com/api-information/signup) with a project name and a description of the use. RemuxForge needs the key only, without a PIN.
- **TMDB**: with a [themoviedb.org](https://www.themoviedb.org) account, open your account settings, follow the API link and register for a key, accepting the terms of use. TMDB suggests a desktop browser for the request. The same page shows the API Read Access Token, which RemuxForge accepts in place of the key.

The settings are saved as plain text in `media-catalog-settings.json` in the data folder; on macOS and Linux only your user can read the file.

## Notifications

![Notifications settings](images/settings-notifications.png)

**Notifications** sends a message when a long job finishes, ends with errors or needs you, so you can leave the computer while it runs. RemuxForge sends it to an [Apprise API](https://github.com/caronc/apprise-api) server, which forwards it to the services you use: e-mail, Telegram, Discord, ntfy, Pushover and the other services supported by [Apprise](https://github.com/caronc/apprise). To run the server next to RemuxForge in Docker, see [Docker](Docker#notifications-with-apprise).

| Field | What it does |
|---|---|
| **Enable notifications** | Turns the sending on. |
| **Apprise URL:** | The address of the server followed by `/notify/` and the key of an Apprise configuration, for example `http://apprise:8000/notify/remuxforge`. |
| **Username:** and **Password:** | The Basic Auth credentials of the server, when it has `APPRISE_AUTH_REQUIRED=yes`. A saved password shows "Saved: type a new one to replace it", and **Remove** empties it. |
| **Events:** | Which outcome of which job sends a notification. All of them start ticked. |

The services that receive the message are the ones saved on the Apprise server under that key. RemuxForge sends the message without tags, so Apprise delivers it to the URLs of the configuration that have no tag.

| Job | Finished | Errors | Action required |
|---|---|---|---|
| **Remux · analysis** | Analysis of the batch done, every episode ready to mux. | Episodes in error, or the analysis stopped by an error. | Episodes with a map to review in the [EditMap editor](Remux-EditMap-Editor). |
| **Remux · mux** | Every episode of the batch done. | Episodes failed, or the mux stopped by an error. | |
| **AI translation** | AI review done: the translation is ready for your review. | Translation paused by the usage limit, or stopped by an access or service error. | Glossary to approve, or files blocked. |
| **Project** | Run finished. | Run finished with stuck episodes, or stopped by an error. | The run stopped in the **Action required** state. |

Each operation sends one message, with up to 10 episodes listed by name. **Stop** never sends a notification. In a [Project](Project), the commands on a single episode (**Repeat** and the other episode actions) send no notification, and the translations started by the run are reported by the Project itself.

**Send test notification** sends a message with the values in the dialog, saved or not. The outcome appears under the button:

| Outcome | Meaning |
|---|---|
| Notification sent | The server accepted the message. |
| The Apprise server denies access | Wrong or missing **Username** and **Password** (HTTP 401 or 403). |
| Key not found on the Apprise server | The key at the end of the URL has no configuration on the server (HTTP 404). |
| Apprise did not deliver to every service | At least one service of the configuration failed, or no URL of the configuration is untagged (HTTP 424). |
| Request rejected by the Apprise server: check the Apprise URL | HTTP 400. |
| The Apprise server answered with status *N* | Any other HTTP status. |
| Apprise server unreachable | Wrong address or port, or server stopped; the error follows the message. |
| The Apprise URL must start with http:// or https:// | The URL has another scheme. |

**Save** stores the settings; **Cancel** leaves them as they were. They are saved as plain text in `notification-settings.json` in the data folder; on macOS and Linux only your user can read the file.

## Audio

![Audio settings](images/settings-audio.png)

**Audio Settings** sets the quality of converted audio. Bitrates depend on the channel layout, so a stereo track and a 5.1 track in the same job each get a suitable value.

| Format | Setting | Range | Default |
|---|---|---|---|
| FLAC | **Compression** | 0-12 | 8 |
| Opus | **Mono**, **Stereo**, **Surround 5.1**, **Surround 7.1** | 64-768 kbps | 128, 256, 510, 768 |
| AAC | **Mono**, **Stereo**, **Surround 5.1**, **Surround 7.1** | 32-1536 kbps | 128, 256, 768, 1024 |
| AC-3 | **Mono**, **Stereo**, **Surround 5.1** | Listed values | 192, 384, 640 |

AC-3 accepts these bitrates: 32, 40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320, 384, 448, 512, 576, 640 kbps. It covers layouts up to 5.1.

FLAC is lossless at every level: a higher level gives a slightly smaller file and takes longer to encode.

The format itself is chosen per job, in the **Processing** step of the [Remux wizard](Remux-Wizard#5-processing).

## Advanced settings

![Advanced settings](images/settings-advanced.png)

**Advanced Settings** has an **Analysis** section for the picture comparison of Automatic sync.

| Field | What it does | Default |
|---|---|---|
| **Per-episode Deep Analysis diagnostics** | Saves the Deep Analysis measurements of each episode. The **Diagnostics** button of the [Remux workspace](Remux-Workspace#the-detail-panel) downloads them as a ZIP. | Off |
| **Hardware acceleration** | Decodes the video on the graphics card during analysis. Turning it on tests the methods ffmpeg offers on this machine; choose one in **Hardware backend**. | Off |
| **Vision backend** | **CPU**, or **Vulkan** to run picture matching and frame fingerprints on the graphics card. Choosing Vulkan tests the device and shows its name. | CPU |
| **Offset search radius** | How far, in milliseconds, Deep Analysis looks for the matching frame around each point. From 5000 to 600000. A larger value finds scenes moved further apart and takes longer. | 120000 |
| **Minimum Deep Analysis coverage** | The share of the episode an EditMap must explain to be accepted. | 90% |

When a test fails, the dialog shows the reason and returns the field to its previous choice: CPU for **Vision backend**, off for **Hardware acceleration**.

**Reset Defaults** restores the values in the table. **OK** saves them.

Vulkan works with a graphics card and driver that support Vulkan; under Docker the device also has to reach the container, see [Docker](Docker). [Remux synchronization](Remux-Synchronization#analysis-settings) explains how these settings affect the analysis.

## Encoding profiles

![Encoding profiles](images/settings-encoding-profiles.png)

**Video Encoding Profiles** stores the settings for re-encoding the video. The **Video encoding** field of the [Remux wizard](Remux-Wizard#video) offers these profiles by name; **Create encoding profile** opens this dialog.

Under **Profiles**, choose a profile from the list, **New** to create one, **Delete** to remove it. Under **Settings**:

| Field | libx264 (H.264) | libx265 (HEVC) | libsvtav1 (AV1) |
|---|---|---|---|
| **Preset** | `ultrafast` to `placebo`; slower presets compress better | `ultrafast` to `placebo` | `0` to `13`; 0 is the slowest and best |
| **Tune** | `default`, `film`, `animation`, `grain`, `stillimage`, `psnr`, `ssim`, `zerolatency`, `fastdecode` | `default`, `psnr`, `ssim`, `grain`, `zerolatency`, `fastdecode`, `animation` | `0 - VQ (Psychovisual)`, `1 - PSNR`, `2 - SSIM` |
| **Profile** | `default`, `baseline`, `main`, `high`, `high10`, `high422`, `high444` | `default`, `main`, `main10` and the other HEVC profiles | N/A |
| **Bit depth** | 8 and 10 bit, 4:2:0, 4:2:2 and 4:4:4 | 8, 10 and 12 bit, 4:2:0, 4:2:2 and 4:4:4 | 8 and 10 bit, 4:2:0 |
| **Rate mode** | `crf`, `bitrate` | `crf`, `bitrate` | `crf`, `qp`, `bitrate` |
| **CRF** / **QP** | 0-51, default 23 | 0-51, default 28 | 0-63, default 35 |
| **Bitrate (kbps)** and **Passes** | With `bitrate`; 1 or 2 passes | With `bitrate`; 1 or 2 passes | With `bitrate` |
| **Film grain** | N/A | N/A | 0 (disabled) to 50, with **Film grain denoise** |

A lower CRF gives higher quality and larger files. **Extra params** adds encoder options for anything the dialog does not list.

RemuxForge encodes with these three software encoders. Hardware acceleration in **Advanced settings** applies to the analysis.

## Theme and language

The **Theme** menu offers Default, Dark, Humanistic, Humanistic Dark, Material, Material Dark (the default), Software, Software Dark, Standard and Standard Dark. The **Language** menu switches the interface between English and Italian. Both choices are saved and restored at the next start.

## Data and environment

RemuxForge keeps all its settings in one folder, `.remux-forge`:

| Edition | Location |
|---|---|
| WebUI and CLI | Next to the program, or inside the folder set by `REMUXFORGE_DATA_DIR` |
| Desktop on Windows | `%LOCALAPPDATA%\RemuxForge\.remux-forge` |
| Desktop on macOS | `~/Library/Application Support/RemuxForge/.remux-forge` |
| Docker | `/data/.remux-forge`, in the `/data` volume |

Contents:

```text
.remux-forge/
├── appsettings.json           every setting on this page, plus the remux presets
├── ai-credentials.json        AI connection, preset wizard model and Max rounds
├── media-catalog-settings.json  TheTVDB and TMDB keys, default language
├── notification-settings.json  Apprise URL, server credentials, events
├── translation-projects/      AI subtitle translation projects
├── translation-jobs/          AI subtitle translations in progress or finished
├── presets/metadata/          Metadata presets
├── temp/                      intermediate files (the default temp folder)
├── deepanalysis-diagnostics/  Deep Analysis diagnostics, when turned on
└── framesync-diagnostics/     constant delay check diagnostics, written by the CLI on request
```

The ffmpeg downloaded by **[ Download ]** is saved in the same folder. The WebUI and the CLI share the folder, so profiles, audio defaults and presets created in one are available in the other. Copying `.remux-forge` moves a complete configuration to another machine; then check **Tool paths**, which are specific to each machine.

The environment variables `REMUXFORGE_DATA_DIR`, `REMUXFORGE_PORT`, `REMUXFORGE_LANG` and `REMUXFORGE_LOG_FILE` are described in [CLI](CLI#environment-variables).

## Next

- [Deploy](Deploy)
- [Docker](Docker)
- [Troubleshooting](Troubleshooting)
