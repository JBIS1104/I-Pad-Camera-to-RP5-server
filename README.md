# MJPEG Server (iPad Camera to RP5)

Lightweight Flask server for receiving JPEG frames and streaming them as MJPEG to a browser UI.

## What this does

- Accepts uploaded JPEG frames via `POST /upload`
- Streams the latest frames via `GET /mjpeg` (multipart MJPEG)
- Serves your frontend from `Billy_P_Website/VideoStreamApp`
- Provides a basic health/status endpoint at `GET /status`

## Tech Stack

- Python 3
- Flask

## Project Structure

- `app.py` — Flask app with upload + stream endpoints
- `requirements.txt` — Python dependency list

## Requirements

- Python 3.9+
- `pip`

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
python app.py
```

Server runs on:

- `https://0.0.0.0:8001`
- local test URL: `https://localhost:8001`

Note: `ssl_context="adhoc"` generates a self-signed cert. Your browser/device may show a security warning; proceed for local testing.

## API Endpoints

### `POST /upload`
Uploads raw JPEG bytes as the latest frame.

- Body: raw JPEG binary
- Response:
  - `200 OK` on success
  - `400` if body is empty

### `GET /mjpeg`
Returns multipart MJPEG stream (`multipart/x-mixed-replace`).

Use this in `<img src="/mjpeg">` or any MJPEG-compatible viewer.

### `GET /status`
Returns stream status:

- `no frames` (if nothing uploaded yet)
- `last frame: <seconds>s ago`

## Frontend Static Hosting

The server serves static files from:

`../Billy_P_Website/VideoStreamApp`

So make sure that folder exists relative to `app.py` when running.

## CORS

CORS is enabled for all origins (`*`) with:

- `GET, POST, OPTIONS`
- `Content-Type`

## Notes

- In-memory frame buffer only (latest frame kept)
- No persistence/database
- Intended for local network prototyping and real-time viewing
