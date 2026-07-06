# Peso Reader 🔊💵

An offline, audio-first Philippine peso bill reader built for the Raspberry Pi. It uses a ribbon (CSI) camera and a YOLOv8 model to detect and identify peso denominations in real time, then announces the result out loud — built with blind and visually-impaired users in mind.

## Features

- **Offline detection** — runs entirely on-device using Picamera2 + a local YOLOv8 model (`best.pt`), no internet required at runtime
- **Full audio cue system** (via `pyttsx3` text-to-speech):
  - Denomination announcement (e.g. "one hundred pesos")
  - Device on / off
  - No money detected
  - Overlapping / multiple bills ("Only one bill please")
  - Dirty / blurry camera lens warning (Laplacian blur detection)
  - Replay last detection
  - Idle warning + auto-off after 30s of inactivity
  - Battery cues (charging, low battery, fully charged, unplugged) — hooks ready, needs hardware (e.g. fuel gauge / GPIO) wired in
- **Live MJPEG video stream** with bounding-box overlay, served over Flask
- **Simple web UI** (`templates/index.html`) for viewing the camera feed and triggering detection from a phone or browser on the same network
- **REST API** for detection, settings, power, and status (see below)

## Hardware

- Raspberry Pi (tested with Picamera2 / libcamera stack — Pi 4 or newer recommended)
- Official Pi Camera Module (ribbon/CSI, not USB) — required since the project uses `Picamera2`
- Speaker or headphones for TTS output
- *(Optional, not yet wired)* battery/power management module for the battery cue features

## Software Requirements

- Python 3.9+ (whatever your Raspberry Pi OS ships with libcamera support)
- Raspberry Pi OS Bullseye/Bookworm with camera stack enabled (`libcamera`, `picamera2`)

### Python dependencies

```bash
pip install flask flask-cors opencv-python-headless numpy ultralytics pyttsx3
```

`picamera2` and `libcamera` python bindings come pre-installed on Raspberry Pi OS, or install via apt:

```bash
sudo apt install -y python3-picamera2 python3-libcamera
```

For TTS (`pyttsx3`) on Linux, you'll also need `espeak`:

```bash
sudo apt install -y espeak
```

## Project Structure

```
peso_reader/
├── main.py                   # One-time script to pull the training dataset from Roboflow
├── peso_reader_server.py     # Main Flask app — camera, detection, TTS, all API routes
├── templates/
│   └── index.html            # Web UI (camera feed + controls)
└── best.pt                   # Your trained YOLOv8 weights (not included — see below)
```

> **Note:** `best.pt` (the trained model weights) is expected in the same folder as `peso_reader_server.py`. It isn't included in this archive — you'll need to add your trained/exported weights there before running the server.

## Setup

1. **Enable the camera** on your Pi (`sudo raspi-config` → Interface Options → Camera, or already enabled by default on recent Raspberry Pi OS with `libcamera`).

2. **Install dependencies** (see above).

3. **Get your model weights.** Either:
   - Train/export your own YOLOv8 model on the peso denomination dataset and place the resulting `best.pt` next to `peso_reader_server.py`, or
   - Use `main.py` to pull the dataset from Roboflow to train locally:
     ```bash
     export ROBOFLOW_API_KEY="your-api-key-here"
     python main.py
     ```
     > ⚠️ The API key used to live hardcoded in `main.py`. It's now read from the `ROBOFLOW_API_KEY` environment variable instead — make sure to rotate that old key on Roboflow's dashboard since it was previously exposed in plaintext in this file, then set your (new) key as an env var before running.

4. **Run the server:**
   ```bash
   python peso_reader_server.py
   ```
   On startup, the console prints the local network address, e.g.:
   ```
   📱 Access: http://<your-pi-ip>:5000
   ```

5. **Open that address** in a browser on the same network (phone or laptop) to view the live feed and trigger detections.

## API Reference

| Method | Endpoint          | Description                                      |
|--------|-------------------|---------------------------------------------------|
| GET    | `/`               | Web UI                                            |
| GET    | `/video_feed`     | MJPEG live camera stream                          |
| POST   | `/api/detect`     | Run detection on current frame, speaks result     |
| POST   | `/api/replay`     | Replay the last spoken detection                  |
| POST   | `/api/power`      | Turn device on/off — body: `{"on": true/false}`   |
| POST   | `/api/test_audio` | Test a specific audio cue — body: `{"cue": "..."}`|
| POST   | `/api/battery`    | Update battery status (for hardware integration) — body: `{"level": 0-100, "charging": true/false}` |
| GET    | `/api/status`     | Current device/model/battery status               |
| GET    | `/api/history`    | Last 10 detection results                          |
| POST   | `/api/settings`   | Update confidence threshold / idle timeout / auto-off toggle |

## Configuration

Key tunables live at the top of `PesoReaderOfflineRibbon.__init__` in `peso_reader_server.py`:

- `confidence_threshold` (default `0.30`) — minimum detection confidence
- `iou_threshold` (default `0.45`) — NMS IoU threshold
- `imgsz` (default `640`) — inference image size
- `idle_timeout` (default `30s`) — auto-off delay when `auto_off_enabled` is on
- `blur_threshold` (default `100`) — Laplacian variance cutoff for "dirty camera" detection

Most of these (confidence, idle timeout, auto-off) can also be changed live via `POST /api/settings` without restarting.

## Roadmap / Not Yet Wired Up

- **Battery hardware integration** — the audio cues and `/api/battery` endpoint are ready, but `update_battery_status()` needs to actually be called from a real fuel-gauge/GPIO reading loop.
- **`best.pt` packaging** — decide how you want to ship/version the trained weights (not currently in this repo).

## Credits

Detection model trained via [Roboflow](https://roboflow.com) on a Philippine peso dataset. Built with Ultralytics YOLOv8, Picamera2, Flask, and pyttsx3.
