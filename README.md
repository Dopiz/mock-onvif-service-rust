# mock-onvif-service-rust

Turn video files into ONVIF cameras. Upload a clip in the Web UI and it becomes a looping RTSP stream with its own ONVIF Device and Media endpoints, so an NVR (UniFi Protect and others) adopts it like a real camera. Useful for NVR / VMS testing, CI for video pipelines, and development fixtures.

One ~5 MB binary serves the Web UI, the REST API and every camera's ONVIF endpoint. FFmpeg does the transcoding and [mediamtx](https://github.com/bluenviron/mediamtx) serves RTSP.

![Demo: upload a video, play its RTSP stream, adopt the camera in an NVR](docs/demo.gif)

This is the Rust rewrite of [mock-onvif-service](https://github.com/Dopiz/mock-onvif-service) (Python). See [Differences from the Python service](#differences-from-the-python-service).

## Quick start

### Docker

Needs Docker with BuildKit (`docker buildx version` must work).

```bash
git clone https://github.com/Dopiz/mock-onvif-service-rust.git
cd mock-onvif-service-rust
EXTERNAL_IP=192.168.1.100 docker compose up -d    # your host's LAN IP
```

Open `http://localhost:9999`. `EXTERNAL_IP` is the address NVRs use to reach the host; without it the cameras advertise the container's bridge IP.

The service container is limited to 4 CPUs and 4 GB (`cpus` / `mem_limit` in `docker-compose.yml`). Docker refuses to start it when the Docker VM has fewer CPUs: give the VM at least 4 (for example `colima start --cpu 4 --memory 6`) or lower the limits.

### From source

Needs a Rust toolchain to build, and `ffmpeg` plus `mediamtx` on the `PATH` to run.

```bash
cargo build --release          # → target/release/mock-onvif
mediamtx mediamtx.yml &        # RTSP server on 8554
target/release/mock-onvif      # Web UI on http://localhost:9999
```

The service reads `.env` from the working directory (start from `.env.example`) and stores `data/` and `logs/` there.

```bash
target/release/mock-onvif healthcheck   # exit 0 when the local service answers /health
target/release/mock-onvif --version
```

## Usage

### Create a camera

1. Open the Web UI and drop a video file on **DEPLOY NEW CAMERA**.
2. Choose the settings:
   - **Camera count**: one camera, or several cameras that share the same video.
   - **Quality**: a preset (`720p` to `5K`) or a custom resolution, frame rate and bitrate.
   - **Sub profile** (single cameras): a second 360p / 24 fps / 750 kbps stream, offered over ONVIF as `Profile_2`.
   - **Trim / speed**: cut the clip or change its playback speed.
   - **Network mode**: shown only when per-camera IPs are configured (see [Network modes](#network-modes)).
3. The video is transcoded once to H.264/AAC, then looped to RTSP without re-encoding. The camera card shows its RTSP and ONVIF addresses.

Cameras are stored in `data/service.db` and come back after a restart.

### Add it to an NVR

With UniFi Protect as the example: **Devices → `?` → try advanced adoption**, then enter

| Field | Value |
|---|---|
| IP address | the camera's ONVIF address, e.g. `192.168.1.100:12000` |
| Username | `test` |
| Password | `pass` |

The cameras accept any username and password. `test` / `pass` are only the values the REST API returns with each camera (`ONVIF_USERNAME` / `ONVIF_PASSWORD`).

### Check a stream

```bash
# Stream information
ffprobe -v error -rtsp_transport tcp \
  -show_entries stream=codec_name,width,height,r_frame_rate -of compact \
  rtsp://192.168.1.100:8554/<camera-id>

# Watch it
ffplay -rtsp_transport tcp rtsp://192.168.1.100:8554/<camera-id>
```

`-rtsp_transport tcp` avoids lost UDP packets when RTSP goes through Docker's port forwarding.

```bash
# ONVIF
curl -s http://192.168.1.100:12000/onvif/device_service \
  -H 'Content-Type: application/soap+xml' \
  -d '<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"><s:Body><GetDeviceInformation xmlns="http://www.onvif.org/ver10/device/wsdl"/></s:Body></s:Envelope>'
```

## Network modes

Every camera is served on one `(IP, port)` pair. Three ways to hand those out:

| Mode (`network_mode`) | Camera address | Needs |
|---|---|---|
| `port` | host IP, one port each from `ONVIF_PORT_MIN..MAX` | nothing (default) |
| `ip` | its own LAN IP, port `CAMERA_IP_ONVIF_PORT` (80) | an IP source |
| `group_ip` | one LAN IP for the whole upload, one port each | an IP source |

The mode is chosen per upload (the Web UI shows a picker when an IP source is configured; the REST field is `network_mode`). Without the field, uploads use `ip` when an IP source is configured and `port` otherwise. Modes can be mixed freely on one host.

### IP sources (`CAMERA_IP_SOURCE`)

| | `alias` | `macvlan` |
|---|---|---|
| How | `ip addr add` on an existing NIC | one `cam_<id8>` sub-interface per IP |
| MAC address | shared with the host | unique per IP |
| DHCP | no, static range only | optional (`CAMERA_IP_DHCP=true`, needs `dhclient`) |
| Works on | any NIC, any VM, Wi-Fi | wired NICs; on a VM the virtual switch must allow promiscuous mode / forged MACs |
| Host can reach the camera IPs | yes | not by default (macvlan isolation) |

Use `alias` unless the NVR must see a distinct MAC per camera. Both need Linux, the `ip` command and `CAP_NET_ADMIN`; port 80 also needs `CAP_NET_BIND_SERVICE` (or set `CAMERA_IP_ONVIF_PORT` above 1024).

Keep `CAMERA_IP_START..END` outside the router's DHCP pool: the service does not check whether another device already uses an address. Addresses the service adds are removed on shutdown and added back on the next start.

`RTSP_USE_CAMERA_IP=true` makes the advertised RTSP URL use the camera's own IP instead of the host IP. Turn it on when mediamtx runs on the same host or with host networking (it then answers on every address); leave it off when mediamtx is in a separate bridge-network container.

## Configuration

Settings are environment variables, also read from `.env` in the working directory. `.env.example` lists all of them with their defaults. The ones most often changed:

| Variable | Default | Meaning |
|---|---|---|
| `SERVER_PORT` | `9999` | Web UI and REST API |
| `EXTERNAL_IP` | auto-detected | Address advertised to NVRs. Set it in Docker bridge mode |
| `MEDIAMTX_HOST` / `MEDIAMTX_PORT` | `127.0.0.1` / `8554` | RTSP server the streams are pushed to |
| `ONVIF_PORT_MIN` / `ONVIF_PORT_MAX` | `12000` / `13000` | ONVIF ports of cameras in `port` mode |
| `ONVIF_USERNAME` / `ONVIF_PASSWORD` | `test` / `pass` | Returned by the REST API; any credentials are accepted |
| `MAX_UPLOAD_MB` | `500` | Largest upload (HTTP 413 above it) |
| `MAX_VIDEO_SIZE_MB` | `1024` | Largest transcoded file |
| `WATCHDOG_ENABLED` | `true` | Restart dead streams and listeners |
| `DATA_DIR` / `LOGS_DIR` | `./data` / `./logs` | Storage locations |
| `LOG_LEVEL` | `info` | `debug` also logs every ONVIF request |

Per-camera IPs:

| Variable | Default | Meaning |
|---|---|---|
| `CAMERA_IP_SOURCE` | `none` | `none`, `alias` or `macvlan` |
| `CAMERA_IP_IFACE` | auto | Parent NIC. alias: the default-route NIC; macvlan: `eth1`, else auto-detected |
| `CAMERA_IP_SUBNET` | `192.168.0.0/24` | Only the prefix length is used |
| `CAMERA_IP_START` / `CAMERA_IP_END` | `192.168.0.201` / `.250` | Static range |
| `CAMERA_IP_DHCP` | `false` | macvlan only |
| `CAMERA_IP_ONVIF_PORT` | `80` | ONVIF port of cameras in `ip` mode |
| `RTSP_USE_CAMERA_IP` | `false` | Advertise RTSP on the camera's IP |

The Python service's names still work as fallbacks: `MACVLAN_ENABLED=true` selects `macvlan`, and `MACVLAN_PARENT_IFACE`, `MACVLAN_DHCP`, `MACVLAN_SUBNET`, `MACVLAN_IP_START`, `MACVLAN_IP_END` fill the matching `CAMERA_IP_*` value.

## Deployment

### Docker, bridge network (port mode)

```bash
EXTERNAL_IP=192.168.1.100 docker compose up -d
docker compose logs -f mock-camera
docker compose down
```

Ports: `9999` (Web UI / REST), `8554` (RTSP), `12000-12999` (ONVIF, one per camera). `./data` and `./logs` are mounted into the container.

The container only receives the variables listed under `environment:` in the compose file; add a line there for any other setting (for example `LOG_LEVEL`). Do not set `MEDIAMTX_HOST` in `.env` for this mode: the default, `mediamtx`, is the RTSP container's name, and `127.0.0.1` would point the service at itself.

### Docker, host network (per-camera IPs on a Linux host)

```bash
# .env: CAMERA_IP_START / CAMERA_IP_END / CAMERA_IP_SUBNET for your LAN
docker compose -f docker-compose.hostnet.yml up -d
```

Both containers use the host's network stack, so camera IPs appear directly on the host NIC and RTSP is reachable on each of them. Linux only: on macOS and Windows the "host" is Docker's VM, not your machine.

### systemd (no Docker)

See `deploy/mock-onvif.service`: copy the binary to `/usr/local/bin`, put the settings in `/etc/mock-onvif.env`, and enable the unit. mediamtx must run as its own service.

## REST API

Served on `SERVER_PORT`.

| Method | Path | Request | Success |
|---|---|---|---|
| `GET` | `/` | | Web UI |
| `POST` | `/upload` | `multipart/form-data`: `file` (required); optional `camera_count`, `network_mode`, `sub_profile`, `camera_name`, `width`, `height`, `fps`, `video_bitrate`, `audio_bitrate`, `trim_start`, `trim_end`, `speed`, `extend_last_frame` | `201` `{"cameras": [...], "count": n}` |
| `GET` | `/cameras` | | `200` `{"cameras": [...]}` |
| `GET` | `/cameras/<id>` | | `200` camera object |
| `DELETE` | `/cameras/<id>` | | `200` `{"status": "deleted", "id": "<id>"}` |
| `GET` | `/snapshots/<filename>` | | `200` JPEG thumbnail |
| `GET` | `/config` | | `200` validation ranges, `network_modes`, `default_network_mode` |
| `GET` | `/health` | | `200` `{"status": "ok", "cameras": n}` |

A camera object has `id`, `rtsp_url`, `onvif_url`, `onvif_port`, `rtsp_port`, `snapshot_url`, `username`, `password`, `width`, `height`, `fps`, `video_bitrate_mbps`, `sub_profile`, `manufacturer`, `network_mode`, `created_at`, `video_path`, `ffmpeg_pid` and `onvif_pid` (always `null`); plus `shared_video_id` for cameras that share a video, `camera_ip` for cameras with their own IP, and `ffmpeg_pid_sub` / `rtsp_url_sub` with a sub profile.

Errors are JSON `{"error": "<message>", "type": "<name>"}` with the matching status (`400`, `404`, `405`, `413`, `503` when no ONVIF port is free, `500`). Invalid upload fields return `400` `{"error": "validation failed", "details": [...]}`.

```bash
curl -F file=@clip.mp4 -F width=1280 -F height=720 http://localhost:9999/upload
curl http://localhost:9999/cameras
curl -X DELETE http://localhost:9999/cameras/<id>
```

## How it works

```
HTTP (axum, port 9999)         ←── Web UI (compiled in) / REST
     │
     ▼
lifecycle::create_cameras()        Rollback stack: every step registers its undo
     ├─► transcoder::transcode()         ←── ffmpeg.rs builds the command
     ├─► transcoder::generate_snapshot()
     ├─► ports / ipnet                    ←── port, own IP, or group IP
     └─► start_runtime()                  ←── shared tail: create / batch / restore
           ├─► db::CameraRepository::upsert()   SQLite: data/service.db
           ├─► supervisor::start_ffmpeg()       child process → mediamtx
           ├─► onvif::OnvifServers::start()     in-process listener per camera
           └─► registry.put(RuntimeState)

Background tasks: watchdog (15 s), orphan scan of ./data (1 h), log sweep (24 h)
```

On disk:

```
data/
  service.db                # SQLite, the source of truth
  videos/                   # *.mp4 (and *_sub.mp4 with a sub profile)
  snapshots/                # *.jpg
logs/
  ffmpeg/ffmpeg_<id8>.log   # rotated, 3 MB × 4
```

A file in `data/videos` or `data/snapshots` that no camera references is deleted by the hourly scan.

| Module | Responsibility |
|---|---|
| `main.rs` | Entry point, signals, graceful shutdown, `healthcheck` |
| `app.rs` | `App`: shared state passed around as `Arc<App>` (no globals) |
| `config.rs` | Every env var |
| `error.rs` | `ServiceError`, one HTTP status per variant |
| `schemas.rs` | Upload validation, validation ranges, `NetMode` |
| `db.rs` | SQLite repository |
| `lifecycle.rs` | Create / batch / delete / restore / shutdown orchestration |
| `rollback.rs` | Undo stack used by every multi-step flow |
| `registry.rs` | In-memory runtime state (process handles are never persisted) |
| `ffmpeg.rs` | Pure functions returning FFmpeg argv lists |
| `transcoder.rs` | Runs transcode, sub-stream and snapshot commands |
| `supervisor.rs` | FFmpeg child processes: spawn, log capture, stop + reap |
| `rotlog.rs` | Rotating log file (3 MB × 4) |
| `ports.rs` | ONVIF port allocator |
| `ipnet.rs` | Per-camera IPs: alias and macvlan |
| `onvif/soap.rs` | Pure SOAP response builders |
| `onvif/server.rs` | One HTTP listener per camera |
| `watchdog.rs` | Restart dead streams / listeners, with backoff and parking |
| `cleaner.rs` | Orphan scan of `data/`, age sweep of `logs/` |
| `api.rs` | REST routes, upload handling, embedded Web UI (`static/`) |

## Tests

```bash
cargo test                 # 88 unit tests + 17 end-to-end tests
cargo clippy --all-targets
```

- `src/onvif/soap.rs` → `golden_cases_match_python` compares 54 SOAP responses byte for byte with the Python service's handlers (`tests/golden/soap_cases.json`). To regenerate the fixture after the Python handlers change: `python3 tests/golden/generate.py /path/to/mock-onvif-service`.
- `tests/service.rs` drives the REST API through real FFmpeg transcodes: create, batch, delete, restart/restore, rollback on failure, all three network modes (the `ip` commands are faked and loopback addresses stand in for LAN IPs), and the watchdog.

Tests print `SKIPPED` and pass without checking anything in two cases:

- FFmpeg with libx264 is not installed (every test that creates a camera).
- `127.0.0.11` cannot be bound (the four per-camera-IP tests). That is the case on macOS, so run the suite on Linux to cover the `ip` and `group_ip` modes.

Not covered by the tests: pairing with a real NVR, and the real `ip` / `dhclient` commands on a real interface.

## Differences from the Python service

The REST API, Web UI, database schema, env var names and ONVIF SOAP responses are the same as in [mock-onvif-service](https://github.com/Dopiz/mock-onvif-service). An existing `data/` directory can be reused (this version adds a nullable `net_mode` column, which the Python service ignores).

| | Python | Rust |
|---|---|---|
| ONVIF endpoints | one `onvif_server.py` process per camera (~25 MB each), or the opt-in dispatcher | always in-process: one listener per camera in the same binary |
| Per-camera LAN IP | macvlan only | macvlan **or** IP alias, selectable per upload, plus one IP per batch |
| ONVIF start failure | detected after a 1 s sleep | detected immediately (the bind fails) |
| Install | Python 3.13 + uv + venv | one binary (Web UI included) |
| `onvif_pid` in the API | subprocess PID | always `null` |
| `logs/onvif/` | per-camera request log | not written (requests are logged at `LOG_LEVEL=debug`) |
| Legacy `data/cameras/*.yaml` | imported on boot | not imported: start the Python service once to migrate |
| Batch where no camera starts | `201` with an empty list | the first error, and the shared files are removed |

`ONVIF_DISPATCHER_ENABLED` is ignored: the in-process model is the only one.

### Benchmark

Measured on 2026-12-27 with `bench/bench.py`, before the Rust code moved to this repository, and not re-run since. One run per variant, no averaging.

| Test setup | |
|---|---|
| Machine | Linux cloud container, 4 vCPU, 16 GB RAM (CPU model, kernel and FFmpeg version were not recorded) |
| How the services ran | Directly on the host, no Docker; mediamtx on the same machine |
| Load | 50 cameras: 1 from a first upload, then 49 from one batch upload |
| Source clip | 10 s, 1280×720, 25 fps test pattern with a sine tone (H.264 / AAC) |
| Upload settings | 640×360, 25 fps, 1 Mbps |
| What is measured | The service process and its children, without FFmpeg: FFmpeg is the same in every variant and dominates total resource use |


| | Python, subprocess mode (default) | Python, dispatcher mode | Rust |
|---|---|---|---|
| Service memory, 50 cameras (PSS) | 1108 MB | 48 MB | 6 MB |
| Service memory per camera | 21.4 MB | 0.12 MB | 0.03 MB |
| Service memory, idle | 37 MB | 43 MB | 4.5 MB |
| Service processes / threads | 51 / 354 | 1 / 104 | 1 / 7 |
| Cold start (launch to `/health` answering) | 0.21 s | 0.62 s | 0.02 s |
| Create the first camera (includes the transcode) | 2.1 s | 1.1 s | 1.0 s |
| Create 49 cameras (after the shared transcode) | 4.3 s | 1.6 s | 1.3 s |
| Restart: all 50 cameras back | 3.5 s | 0.8 s | 0.3 s |
| Shutdown (SIGTERM to exit) | 2.1 s | 7.7 s | 0.1 s |
| ONVIF `GetProfiles` latency, p50 / p99 | 0.8 / 1.1 ms | 1.0 / 1.6 ms | 0.13 / 0.33 ms |
| Service CPU at steady state | 1.4 % of a core | 1.4 % | 0.35 % |
| Install footprint (without FFmpeg) | 52 MB venv (with dev tools) + Python 3.13 | same | 4.8 MB binary |

Memory is PSS summed over the service's processes. Latency is 300 sequential `GetProfiles` requests to one camera over loopback. CPU is averaged over 20 s with all 50 cameras streaming.

What this does not show: transcoding speed and stream quality are FFmpeg's and do not change, and Docker image sizes were not measured.

`bench/bench.py` produces these numbers (Linux only; see its header). It starts its own service and refuses to run when its port (`BENCH_PORT`, default 9999) is already in use.

## Credits

The demo clip is from [Big Buck Bunny](https://peach.blender.org/), © Blender Foundation, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
