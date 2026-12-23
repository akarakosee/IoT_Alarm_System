# IoT Alarm System

Edge-to-server person and face detection system pairing an **AI Thinker ESP32-CAM** JPEG capture client with a **Python Flask** inference backend running **OpenCV Haar Cascade** and **YOLOv5s**.

## Architecture

```mermaid
flowchart LR
    CAM["ESP32-CAM (AI Thinker)"] -->|"POST /detect (multipart JPEG)"| API["Flask Server (:5000)"]
    API --> HAAR["OpenCV Haar Cascade (face)"]
    API --> YOLO["YOLOv5s via PyTorch Hub (person)"]
    HAAR -->|"detected: true/false"| CAM
    YOLO -->|"if detected"| SAVE["captured_images/"]
    YOLO -->|"detected: true/false"| CAM
```

## Operating Modes

| Mode | Capture Interval | Trigger |
| --- | ---: | --- |
| **Normal** | `2500 ms` | Default state / no recent detection |
| **Alarm** | `200 ms` | Entered for `5000 ms` when `detected: true` (`face` or `person`); extends while detections continue |

## API Contract

- **`POST /detect`** — accepts multipart form field `image` (JPEG).
- **Success response (`200`):**
  ```json
  {
    "faces": 1,
    "yolo_detections": [...],
    "detected": true
  }
  ```
- **Error response (`400`):** returned when `image` is missing or empty.
- Frames are saved to `captured_images/` on the server only when a face or person is detected.

## Project Structure

```text
alarm_system/
├── proje_copy/
│   ├── proje_copy.ino    # ESP32-CAM Wi-Fi capture & adaptive polling loop
│   ├── app_httpd.cpp     # Camera HTTP server helpers
│   ├── camera_index.h
│   ├── camera_pins.h     # AI Thinker pin definitions
│   └── partitions.csv
├── requirements.txt
└── server.py             # Flask /detect endpoint (Haar Cascade + YOLOv5s)
```

## Requirements

- **Hardware:** AI Thinker ESP32-CAM board + FTDI / USB-to-serial programmer
- **Firmware libraries:** `esp_camera.h`, `WiFi.h`, `WiFiClient.h`, `ArduinoJson`
- **Server (Python):** `flask`, `pillow`, `numpy`, `torch` (listed in `alarm_system/requirements.txt` alongside `mtcnn`/`tensorflow`), plus **`opencv-python`** (required by `import cv2` in `server.py`; install explicitly if missing from your environment).

## Setup

### 1. Start the Flask Server

```bash
cd alarm_system
pip install -r requirements.txt opencv-python
python server.py
```

The server binds to `0.0.0.0:5000` and downloads pretrained `yolov5s` weights via PyTorch Hub on first run.

### 2. Configure & Flash the ESP32-CAM

Replace these placeholders in `alarm_system/proje_copy/proje_copy.ino` before uploading:

| Variable | Placeholder | Purpose |
| --- | --- | --- |
| `ssid` | `"YOUR_WIFI_SSID"` | Local Wi-Fi network name |
| `password` | `"YOUR_WIFI_PASSWORD"` | Local Wi-Fi password |
| `serverName` | `"YOUR_SERVER_IP"` | IP address of the machine running `server.py` |

Never commit real Wi-Fi credentials to version control. Select **AI Thinker ESP32-CAM** in the Arduino IDE and upload the sketch.
