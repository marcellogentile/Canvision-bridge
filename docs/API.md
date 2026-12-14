# CANVision — Camera & I/O Integration Guide

The CANVision Camera Bridge is a WiFi access point with an Ethernet port, four relay outputs, four dry-contact
inputs and an optional OV5640 5 MP autofocus camera. Your app joins the bridge's WiFi network and talks to it over
a JSON REST API on HTTPS. This document is everything needed to integrate the **camera** and the **digital I/O**:
how to connect, authenticate, read and set pins, configure the sensor, take a still and show a live stream.

The rest of the API — bridge and CANsub status, clock, WiFi and firmware — is summarised in the
[README](../README.md#rest-api).

| Method | Path | Purpose |
|---|---|---|
| POST | [`/api/login`](#1-authenticate) | Start a session |
| GET | [`/api/io`](#io) | All pins with labels and state |
| PUT | [`/api/io/{gpio}`](#switch-an-output) | Switch an output |
| PUT | [`/api/io/labels`](#rename-pins) | Rename pins |
| GET | [`/api/camera`](#camera-status) | Presence, autofocus state, current settings |
| PUT | [`/api/camera`](#camera-settings) | Change settings (partial) |
| POST | [`/api/camera/defaults`](#camera-settings) | Restore factory settings |
| POST | [`/api/camera/focus`](#autofocus) | Run one autofocus cycle |
| GET | [`/api/camera/capture`](#still-capture) | One JPEG frame |
| GET | [`/stream`](#live-stream) | MJPEG live stream |

---

## Connecting

1. Join the WiFi network `CANVision-<hw_id>` (WPA2). The bridge is the gateway at **192.168.4.1**.
2. Base URL: `https://192.168.4.1` or `https://canvision-<hw_id>.local` (mDNS, service `_canvision._tcp` on 443).
   `<hw_id>` is the last 3 bytes of the WiFi MAC in lowercase hex.

### TLS

Everything is HTTPS on **port 443**. Port 80 answers nothing but a `301` to `https://<host>/`.

The certificate is **self-signed and unique to each unit** (ECDSA P-256, SAN for `canvision-<hw_id>.local` and
`192.168.4.1`), generated on first boot and stable across reboots and firmware updates. No CA can sign a name that
only resolves on the bridge's own network, so:

- `curl` needs `-k`; a client library needs its verification disabled, or
- **pin the leaf certificate** on first pairing and warn if the fingerprint changes. This is the recommended
  behaviour for an app. A changed fingerprint means a different unit or an erased configuration.

**Reuse one TLS connection.** The ECDSA handshake runs in software on the ESP32-S3 and costs ~1.3 s; the same
request on a kept-alive connection takes ~50 ms. A client that opens a connection per call is about 25× slower and
will feel broken. The bridge accepts **6 TLS sockets** in total, one of which a live stream holds for its duration.

### Authentication

One user, `admin`. `POST /api/login` returns a token; send it with every other request as, in order of precedence:

1. `Authorization: Bearer <token>` — use this in an app
2. Cookie `cv_session=<token>` — set automatically by the login response
3. `?token=<token>` in the query string — the only option for an `<img>` tag or an MJPEG player

Tokens are 32 hex characters and expire after **12 hours idle**. Sessions live in RAM, so any restart of the
bridge ends them, and changing the admin password ends every session but the one that changed it. **A 401 means
log in again.** Five failed logins from one IP lock that client out for 30 s (`429`).

**While the admin password is still the factory `admin`, every state-changing route answers
`403 {"error":"change the admin password first"}`.** Reads keep working. Walk the user through
`PUT /api/auth/password` (`{"current":"…","password":"…"}`, 8–64 chars) before offering any control; the
`default_password` flag in the login response tells you when it is needed.

### Errors

Non-2xx responses carry `{"error": "…"}`. Request bodies are limited to 2 KB.

| Status | Meaning |
|---|---|
| 400 | Invalid JSON, missing field, or a value out of range |
| 401 | No valid session, or wrong credentials on login |
| 403 | Admin password is still the default |
| 409 | No camera installed, or a stream is already running |
| 429 | Login locked after repeated failures |
| 500 | Hardware failure, e.g. a capture that returned no frame |

---

## 1. Authenticate

```bash
HOST=https://192.168.4.1
TOKEN=$(curl -k -s -X POST $HOST/api/login -H 'Content-Type: application/json' \
        -d '{"user":"admin","password":"…"}' | python3 -c 'import json,sys;print(json.load(sys.stdin)["token"])')
```

**Response** — 200

```json
{ "token": "f28595b3f55dcf398cd4b34ffad55a71", "default_password": false, "default_wifi_password": false }
```

`default_password` / `default_wifi_password` are `true` while the admin or WiFi password is still the shipped one —
show the user a prompt to change it. `POST /api/logout` ends the session.

---

## I/O

Four outputs and four inputs on the bridge header. Outputs are 3.3 V logic and always start **OFF** at power-up.
Inputs are dry contacts to GND with internal pull-ups and 20 ms debounce: `on` means the contact is **closed**.

| GPIO | Direction |
|---|---|
| 4, 5, 6, 7 | out |
| 16, 17, 43, 44 | in |

### Read all pins

`GET /api/io`

```json
{
  "io": [
    { "gpio": 4, "dir": "out", "label": "Ignition relay", "on": false },
    { "gpio": 16, "dir": "in", "label": "Door open", "on": true }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `gpio` | integer | Pin number; use it in the other I/O calls |
| `dir` | string | `out` or `in` |
| `label` | string | User label (default `Output 1`…, `Input 1`…) |
| `on` | boolean | Output: driven HIGH. Input: contact closed |

Poll this for input state — there is no push notification. The web UI polls every 2 s; that is a safe rate.

### Switch an output

`PUT /api/io/{gpio}` with `{"on": true}` → `{"ok": true}`.

`400` if the pin is not an output or `on` is not a boolean. Outputs are not restored after a reboot: they come up
OFF, so re-apply any state your app expects to persist.

```bash
curl -k -X PUT $HOST/api/io/4 -H "Authorization: Bearer $TOKEN" \
     -H 'Content-Type: application/json' -d '{"on":true}'
```

### Rename pins

`PUT /api/io/labels`

```json
{ "labels": { "4": "Ignition relay", "16": "Door open" } }
```

Keys are GPIO numbers as strings; labels are 1–48 bytes UTF-8 with no control characters. Labels are stored in
flash and survive reboots and firmware updates. `400` if a pin does not exist or a label is invalid — entries
before the invalid one are already saved, so re-read `GET /api/io` after a failure.

---

## Camera

The camera is optional and **detected at boot only** — it must be connected with the bridge powered off. Branch on
`installed` from `GET /api/camera`, never on `/stream`: without a sensor the other `/api/camera/*` routes answer
`409 {"error":"camera not installed"}` but `/stream` is not registered at all and answers a plain-text `404`.

### Camera status

`GET /api/camera`

Cheap and safe to poll (the web UI uses 2 s). It does not touch the sensor except to read autofocus state, so it
never queues behind a capture or a settings write.

```json
{
  "installed": true,
  "sensor": "OV5640",
  "autofocus": true,
  "focused": true,
  "focusing": false,
  "stream_path": "/stream",
  "settings": {
    "framesize": "SVGA", "quality": 12,
    "brightness": 0, "contrast": 0, "saturation": 0, "sharpness": 0, "effect": 0,
    "af_mode": "auto",
    "aec": true, "ae_level": 0, "agc": true, "gainceiling": 2,
    "awb": true, "wb_mode": 0,
    "hmirror": false, "vflip": false, "lenc": true, "denoise": true
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `installed` | boolean | **Always present**, and the only field present when `false` |
| `sensor` | string | `OV5640`, or `other` for any other supported sensor |
| `autofocus` | boolean | AF firmware loaded. `false` means `/api/camera/focus` will fail. `true` does not guarantee success — it also fails at `HD`, see [Limits](#limits) |
| `af_error` | string | Present **only** if the AF firmware failed to load, e.g. `ESP_FAIL after 6365ms` |
| `focused` | boolean | The lens reports a lock. Present only when `autofocus` is `true`, `af_mode` is `auto` and the status read succeeded — treat absence as unknown, not as `false` |
| `focusing` | boolean | Same presence rule. Continuous autofocus idles in this state, so it is `true` most of the time and does **not** mean a cycle is about to finish; only `POST /api/camera/focus` drives the lens to `focused` |
| `af_raw` | integer | The sensor's own AF status byte: `0x10` focused, `0x20` focusing, `0x70` idle. Same presence rule |
| `stream_path` | string | Always `/stream`, same origin and port. Use the field rather than hard-coding it |
| `settings` | object | Current settings, identical to what `PUT` returns |

### Camera settings

`PUT /api/camera` — partial update: send only the keys you want to change. They apply to the sensor immediately
and are saved to flash, so they survive a reboot. The response is the **full** settings object, so there is no
need to re-`GET`.

Validation is all-or-nothing: one bad value rejects the whole request with `400 {"error":"invalid camera setting"}`
and nothing changes. Booleans must be JSON booleans, not `0`/`1`. **Unknown keys are ignored silently and still
return 200**, so a typo'd key looks like success — diff the returned object if that matters.

| Field | Type | Range | Default | Notes |
|---|---|---|---|---|
| `framesize` | string | `QVGA` 320×240, `VGA` 640×480, `SVGA` 800×600, `XGA` 1024×768, `HD` 1280×720, `SXGA` 1280×1024, `UXGA` 1600×1200, `FHD` 1920×1080, `QXGA` 2048×1536, `QSXGA` 2560×1920 | `SVGA` | `QSXGA` is the maximum |
| `quality` | integer | 4–63 | 12 | JPEG quantiser; **lower is better and larger**. At `QXGA`/`QSXGA` stay at 8 or higher — see [Limits](#limits) |
| `brightness` | integer | −2…2 | 0 | |
| `contrast` | integer | −2…2 | 0 | |
| `saturation` | integer | −2…2 | 0 | |
| `sharpness` | integer | −2…2 | 0 | |
| `effect` | integer | 0–6 | 0 | 0 none, 1 negative, 2 grayscale, 3 red, 4 green, 5 blue, 6 sepia |
| `af_mode` | string | `auto`, `manual` | `auto` | `auto` = continuous autofocus; `manual` means autofocus **off**, not "position the lens" — the lens stays where it stopped and no AF state is reported. `af_position` is rejected with 400 |
| `aec` | boolean | | `true` | Auto exposure |
| `ae_level` | integer | −2…2 | 0 | Exposure compensation |
| `agc` | boolean | | `true` | Auto gain |
| `gainceiling` | integer | 0–6 | 2 | 0 = 2×, doubling to 6 = 128× |
| `awb` | boolean | | `true` | Auto white balance |
| `wb_mode` | integer | 0–4 | 0 | 0 auto, 1 sunny, 2 cloudy, 3 office, 4 home. Only meaningful with `awb` on |
| `hmirror` | boolean | | `false` | Mirror horizontally |
| `vflip` | boolean | | `false` | Flip vertically |
| `lenc` | boolean | | `true` | Lens shading correction |
| `denoise` | boolean | | `true` | Noise reduction. The driver takes a 0–8 level and this sends 0 or 1, so `true` is the weakest setting |

A `PUT` completes in well under 100 ms on a kept-alive connection, except a change of `af_mode`, which costs about
**1.2 s** while the AF controller acknowledges. The two frames already in flight are discarded after any change,
so a capture taken immediately afterwards shows the new settings.

`POST /api/camera/defaults` (no body) restores every field above and returns the full settings object.

**Status codes** for both: 200; 400 invalid value or missing body; 401; 403 default admin password; 409 no camera.

### Autofocus

`POST /api/camera/focus` — no body. Runs one autofocus cycle and returns `{"ok":true}` as soon as the cycle is
commanded; it does **not** wait for the lens. Poll `GET /api/camera` for `focusing` → `focused`.

`400 {"error":"autofocus unavailable"}` means one of: the AF firmware never loaded (`"autofocus": false`, with
`af_error`), `af_mode` is `manual`, or the resolution is `HD`. Check `autofocus` before offering a focus button.

### Still capture

`GET /api/camera/capture` — one complete JPEG (`FFD8`…`FFD9`) at the current resolution.
`Content-Type: image/jpeg`, `Cache-Control: no-store`.

It works while a stream is running and does not interrupt it, and a slow client downloading a large still does not
stall the rest of the API. **Status codes:** 200; 401; 409 no camera; 500 the sensor returned no frame.

Treat a `500` as "raise the `quality` number and back off", not as "retry immediately" — see [Limits](#limits).

Scene-dependent, at `quality` 12 on a kept-alive connection:

| `framesize` | JPEG bytes | capture time |
|---|---|---|
| QVGA | 2.8 kB | 344 ms |
| VGA | 8.6 kB | 402 ms |
| SVGA | 13.0 kB | 398 ms |
| HD | 25.9 kB | 380 ms |
| SXGA | 43.0 kB | 1191 ms |
| UXGA | 62.1 kB | 1077 ms |
| FHD | 76.5 kB | 1075 ms |
| QXGA | 129.8 kB | 1487 ms |
| QSXGA | 658 kB | 1.4–2.1 s |

Use SVGA or lower for live view and `QSXGA` at quality 8–12 for a still.

### Live stream

`GET /stream` — MJPEG, on the **same origin and port** as the API. A stream on a separate port would need the
browser to accept the self-signed certificate a second time, which an `<img>` tag can never prompt for.

```html
<img src="https://192.168.4.1/stream?token=f28595b3f55dcf398cd4b34ffad55a71">
```

`Content-Type: multipart/x-mixed-replace;boundary=frame`, each part:

```
\r\n--frame\r\nContent-Type: image/jpeg\r\nContent-Length: 12687\r\n\r\n<jpeg bytes>
```

It is also sent **`Transfer-Encoding: chunked`**, with the part header and the JPEG body as separate chunks. A
browser `<img>` and any normal HTTP library handle that transparently; a parser reading the socket directly has to
de-chunk before it will find a boundary. About 11 fps at SVGA. A viewer runs on its own task, so it does not block
the other routes.

Three rules:

- **One viewer at a time.** A second request gets `409 {"error":"a stream is already running"}`; the slot frees as
  soon as the socket closes. Treat that 409 as "busy, retry" — and distinguish it from the no-camera 409 by
  checking `installed` first.
- **The web UI holds that slot.** Any browser tab on the camera page is the one viewer, so your app gets a 409
  until that page is closed. This is the most common surprise when integrating.
- **There is no EOF.** Never read the stream to completion in a test or a health check; it will block forever.
  Read one part and close.

**Status codes:** 200; 401; 409 no camera *or* a stream already running; 503 out of sockets; 404 if no camera was
fitted at boot.

### Limits

- **A frame larger than about 1 MB never arrives**, and the request fails with `500` after ~4 s. At `QSXGA` and
  `QXGA` use `quality` **8 or higher**; below that a detailed scene can exceed the ceiling. The failure is not
  free: repeated empty grabs make the driver re-initialise the sensor, which holds it for seconds and can drop
  unrelated requests.
- **Autofocus cannot be triggered at `HD`** (1280×720), even though `autofocus` reports `true`:
  `POST /api/camera/focus` answers `400 autofocus unavailable` and the status shows `focusing` forever. 720p is the
  one binned 16:9 mode and the AF controller does not answer on its clock. **For 16:9 with autofocus use `FHD`.**
  Leaving `HD` restores autofocus immediately; nothing needs a reboot.
- `af_mode: "manual"` is autofocus **off**. The lens cannot be positioned, which is why `af_position` is rejected.
- The camera is detected at boot only.

---

## A minimal client

Python, standard library only — one kept-alive connection, login, settings, focus, capture and stream.

```python
import http.client, json, re, ssl

class Bridge:
    """One kept-alive TLS connection; opening one per request costs ~1.3 s each."""

    def __init__(self, host, password, user="admin"):
        self.host = host
        self.conn = http.client.HTTPSConnection(host, 443, timeout=20,
                                                context=ssl._create_unverified_context())
        self.hdr = {}
        self.token = self._call("POST", "/api/login",
                                {"user": user, "password": password})["token"]
        self.hdr["Authorization"] = "Bearer " + self.token

    def _call(self, method, path, body=None, raw=False):
        data = json.dumps(body).encode() if body is not None else None
        headers = dict(self.hdr)
        if data:
            headers["Content-Type"] = "application/json"
        self.conn.request(method, path, data, headers)
        r = self.conn.getresponse()
        payload = r.read()
        if r.status >= 400:
            raise RuntimeError(f"{method} {path}: {r.status} {payload.decode(errors='replace')}")
        return payload if raw else json.loads(payload or b"{}")

    # I/O
    def io(self):                 return self._call("GET", "/api/io")["io"]
    def set_output(self, gpio, on):
        return self._call("PUT", f"/api/io/{gpio}", {"on": on})
    def label(self, labels):      return self._call("PUT", "/api/io/labels", {"labels": labels})

    # camera
    def camera(self):             return self._call("GET", "/api/camera")
    def configure(self, **s):     return self._call("PUT", "/api/camera", s)
    def capture(self):            return self._call("GET", "/api/camera/capture", raw=True)
    def focus(self):
        if not self.camera().get("autofocus"):
            return False          # no AF firmware, af_mode=manual, or framesize=HD
        self._call("POST", "/api/camera/focus")
        return True


def stream(host, token):
    """Yield JPEG frames. 409 = another viewer holds the single slot (usually an open web UI tab).

    The stream is chunked, so let http.client de-chunk it rather than reading the socket directly."""
    conn = http.client.HTTPSConnection(host, 443, timeout=20,
                                       context=ssl._create_unverified_context())
    conn.request("GET", "/stream", headers={"Authorization": "Bearer " + token})
    r = conn.getresponse()
    if r.status != 200:
        raise RuntimeError(f"/stream: {r.status} {r.read().decode(errors='replace')}")
    buf = b""
    while True:                               # no EOF: the caller decides when to stop and close
        while b"\r\n\r\n" not in buf:
            buf += r.read(4096)
        head, buf = buf.split(b"\r\n\r\n", 1)
        length = int(re.search(rb"Content-Length: (\d+)", head).group(1))
        while len(buf) < length:
            buf += r.read(length - len(buf))
        yield buf[:length]
        buf = buf[length:]


b = Bridge("192.168.4.1", "…")

for pin in b.io():
    print(pin["gpio"], pin["dir"], pin["label"], pin["on"])
b.set_output(4, True)

b.configure(framesize="SVGA", quality=12)
b.focus()
open("shot.jpg", "wb").write(b.capture())

for i, frame in enumerate(stream("192.168.4.1", b.token)):
    open(f"frame{i}.jpg", "wb").write(frame)
    if i == 4:
        break
```
