# Raspberry Pi Car Dashboard (WebRTC)

> First version of the Pi car controller: peer-to-peer WebRTC video with Firebase signalling.

A browser dashboard for driving a Raspberry Pi robot car: full-screen live video with on-screen D-pad, a virtual joystick and servo sliders, all sent to the car in real time over Socket.IO. Video is streamed peer-to-peer from the Pi with **WebRTC**, using **Firebase Firestore** as the signalling channel, so the car can be driven from anywhere without opening ports.

This is the first version of the project. The later, lower-latency version that relays video through a VPS is [RPi_Streaming_App](https://github.com/hassan-hfk/RPi_Streaming_App).

<p align="center">
  <img src="docs/dashboard.gif" width="800" alt="Car dashboard with on-screen controls, joystick and servo panel"/>
  <br/><i>Dashboard running against the built-in test pattern: D-pad, joystick and servo panel</i>
</p>

**Contents:** [At a glance](#at-a-glance) · [Technical overview](#technical-overview) · [Getting started](#getting-started)

---

## At a glance

**What it is.** A browser dashboard for driving a Raspberry Pi robot car, with live video sent peer-to-peer over WebRTC and controls sent over Socket.IO.

**Why it matters.** WebRTC avoids routing video through a server at all, and using Firestore for signalling means the car needs no open ports. The later RPi_Streaming_App trades this for a simpler relay.

**Highlights**

- WebRTC video from the Pi (aiortc) with Firestore SDP/ICE exchange
- D-pad, analog joystick and three servo sliders
- Test-pattern video source for developing the UI without the car

**Stack:** Python, Flask-SocketIO, aiortc (WebRTC), Firebase Firestore, JavaScript

---

## Technical overview

### Architecture

```mermaid
flowchart LR
    subgraph Pi[Raspberry Pi car]
        CAM[Camera] --> SENDER[rpi_webrtc_sender.py<br/>aiortc video track]
    end
    subgraph Cloud
        FS[(Firebase Firestore<br/>SDP offer / answer + ICE)]
    end
    subgraph Browser
        UI[Dashboard<br/>video + controls]
    end
    SERVER[Flask + Socket.IO<br/>app.py]

    SENDER <-- signalling --> FS
    UI <-- signalling --> FS
    SENDER == WebRTC video ==> UI
    UI -- joystick / D-pad / servo --> SERVER
    SERVER -- motor + servo commands --> Pi
```

- **Video:** the Pi publishes a WebRTC offer to Firestore, the browser answers, and video then flows directly between them.
- **Controls:** button presses, joystick position and servo angles go to the Flask server over Socket.IO and are turned into speed, direction and PWM commands.

### Features

- Full-screen live video with connection and signal status
- Two driving modes: D-pad buttons and an analog virtual joystick (speed + direction from position)
- Servo panel with three sliders and reset, for a pan/tilt camera or arm
- Keyboard controls
- Test-pattern video source so the UI can be developed without the car

### Project structure

```
├── app.py                 # Flask + Socket.IO server, control endpoints
├── config.py              # App settings
├── webrtc_config.py       # Video and Firebase settings
├── firebase_signalling.py # Firestore-based SDP / ICE exchange
├── RPi/rpi_webrtc_sender.py  # Runs on the Pi: camera to WebRTC
├── templates/index.html   # Dashboard
├── static/                # CSS and JS (controls, WebRTC client)
└── docs/                  # Demo recordings
```

### Tech stack

Python · Flask · Flask-SocketIO · WebRTC (aiortc) · Firebase Firestore · OpenCV · JavaScript · Raspberry Pi

---

## Getting started

### Run it

```bash
pip install -r requirements.txt
python app.py              # dashboard at http://localhost:5000
```

On the Pi, add your Firebase service-account details to `webrtc_config.py` (keep them out of git), then:

```bash
python RPi/rpi_webrtc_sender.py
```
