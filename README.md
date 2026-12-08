# Formals — Live Fabric Studio

A buildless browser prototype for instant fabric try-on.

## Run locally

```sh
python3 -m http.server 4175
```

Open `http://localhost:4175`.

## What is implemented

- Saved avatar and live camera modes
- 24 hover/tap fabric swatches
- Independent upper, lower, and outerwear state
- Garment selector for western and Indian garments
- Lazy-loaded MediaPipe Pose Landmarker for camera tracking
- Local command parser and browser speech recognition
- Fast render and an explicitly labelled AI-provider integration state
- Per-interaction texture and tracking timing

Camera access requires localhost or HTTPS. MediaPipe loads from its CDN only after the user enables the camera. The AI-enhanced control demonstrates the asynchronous user experience; it does not claim to call a photorealistic try-on provider.
