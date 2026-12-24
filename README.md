# LIGHT WARS WEB

A mobile-first, camera-powered holographic target game foundation.

## Current foundation
- Rear-camera access through the browser's media API (permission requested only after tapping **Initialize Field**).
- Camera feed remains local to the device; no recording or upload.
- Responsive sci-fi HUD, target spawning, tap-to-collect scoring, streaks, and a 60-second session.
- Simulation fallback when camera access is unavailable.
- No external game backend or account required.

## Run locally
Serve this directory over HTTPS (or localhost), then open it in a modern mobile browser. Camera access requires a secure context.

## Roadmap
- Add device capability detection and a WebXR immersive-AR path where supported.
- Add a camera-overlay fallback for browsers without immersive WebXR.
- Improve spatial placement and visual calibration.
- Profile GPU use and add low-power rendering settings.

## Safety & privacy
This is a fictional holographic target-collection game. The camera stream is processed in the browser and is not recorded or transmitted by this project.
