---
title: RTSP Cams Support
permalink: /rtsp-cams/support/
---

# RTSP Cams Support

RTSP Cams views and records your own RTSP security cameras on iPhone.
No camera yet? Tap **Try Sample Video** on the home screen.

## Requirements

- iOS 17 or later.
- A camera that streams H.264 or H.265 video over RTSP. To record
  sound, the camera's audio must be AAC.
- Smooth playback of very high-resolution streams depends on your iPhone's
  performance.

Tested with simulated cameras and one current commercial RTSP camera; RTSPS
with simulated cameras only.

## Adding a camera

1. Tap **Add Camera** on the home screen, or tap the gear button and then
   **Add Camera**.
2. Enter a name and the camera's stream address, for example
   `rtsp://192.168.1.20:554/stream1` or `rtsps://camera.example.com/live`.
   Without a port, RTSP Cams uses 554 for `rtsp://` and 322 for `rtsps://`.
   Your camera's manual or web settings list its stream path.
3. Enter the camera's username and password under **Login** if it needs one.
4. Tap **Save**, then tap the camera on the home screen.

## Can't connect?

- Check that the camera's RTSP service is turned on, and that the address,
  port and path are correct.
- Allow **Local Network** for RTSP Cams in **Settings › Privacy & Security ›
  Local Network** on your iPhone.
- Make sure your iPhone is on a network that can reach the camera, and turn
  off any VPN or traffic filter to test.
- If the app asks for a password, check the username and password.
- If the video stutters or breaks up, set **Transport** to **TCP** in the
  camera's settings.
- For an RTSPS camera with a self-signed certificate, turn on **Allow
  Self-Signed Certificate**. If the camera's certificate later changes, save
  the camera again to accept the new one.

## Photos and recordings

- In the viewer, tap the camera button to take a photo, or the red button to
  record a video. Photos and videos keep the camera's resolution and are saved
  to Photos.
- A recording starts at the camera's next keyframe and ends one keyframe
  interval after you tap the red button again to stop. Set **Time Between
  Keyframes** to your camera's I-frame interval for accurate timing.
- **Capture Audio** is off by default. Turn it on in the camera's settings to
  record the camera's AAC audio. Follow local recording and consent laws.
- If a capture can't be saved to Photos, it waits under **Settings › Pending
  Captures** (shown only when a capture is waiting), where you can retry,
  export or discard it.
- Photos and videos saved to Photos include the camera's name, host and
  port, never its username, password or stream path.

## Privacy

RTSP Cams has no account, analytics, ads or tracking. See the
[privacy policy](../privacy/).

## Contact

Email [rgiduthuri@gmail.com](mailto:rgiduthuri@gmail.com) for help or feedback.
