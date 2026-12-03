# Starter cameras

This starter includes three cameras. None of the stream hosts, usernames or
passwords belong in this repository: put them in `.env` (see `.env.example`).

## 1. `front_door` — Hanwha PNM-C16013RVQ

A four-sensor (4-channel) mini AI camera. Frigate treats each sensor as its
own stream. This starter wires up sensor `0` (the first sensor) as
`front_door`. Copy the go2rtc + camera blocks and change the sensor number
to `1`, `2` or `3` when you add the other views.

**Hanwha RTSP pattern** (placeholders only):

```text
rtsp://{FRIGATE_RTSP_USER}:{FRIGATE_RTSP_PASSWORD}@{FRIGATE_CAM_FRONT_HOST}:554/<sensor>/profile<N>/media.smp
```

- Sensors are numbered from `0` (first) to `3` (fourth).
- Confirm profiles in the camera's streaming settings. A common layout is
  `profile2` for the main (record) stream and `profile3` for the sub
  (detect) stream.
- Default RTSP port is 554 unless it has been changed on the camera.

**Needed on the camera before Frigate can use it:**

- RTSP enabled.
- A dedicated, view-only RTSP user (do not use the admin login in `.env`).
- Main and sub streams enabled on the sensors you will record.
- Substream sized for detect (for example 1280x720 or lower, around 5 fps).
- The hostname in `FRIGATE_CAM_FRONT_HOST` must resolve on the Haas box.

Reference: [RTSP URL Information for Hanwha Devices](https://support.hanwhavision.com/hc/en-001/articles/47782445700243-RTSP-URL-Information-for-Hanwha-Devices).

## 2. `anpr` — dedicated plate camera

A zoomed, plate-focused camera. Frigate 0.18 includes license plate
recognition (LPR). This starter enables LPR globally and marks `anpr` as
`type: lpr` so Frigate uses dedicated-LPR mode.

The default (non-Frigate+) path is used here: standard object detection is
off on this camera and `objects.track` is empty, because the built-in plate
detector runs on the frame when there is motion. If you later run a
Frigate+ model that natively detects `license_plate`, change this camera to
track `license_plate` instead. See the
[LPR docs](https://docs.frigate.video/configuration/license_plate_recognition/).

The stream path in `config/config.yml` is a common main/sub channel pattern
(`Streaming/Channels/101` and `102`). Replace it with the URL your camera
vendor documents.

**Needed on the camera:**

- RTSP enabled, with a dedicated view-only user.
- A tight view of the lane or driveway where plates are readable.
- A substream if you also want a lower-rate detect/LPR input.
- The hostname in `FRIGATE_CAM_ANPR_HOST` must resolve on the Haas box.

## 3. `pool` — commented out until the AP swap

The pool camera is left commented in `config/config.yml` on purpose. Add it
after the pool-area **U7 Outdoor** swap. That UniFi device is a Wi-Fi
access point, not a camera; it does not provide an RTSP stream.

**Needed later:**

- The actual pool camera online on the new AP, with RTSP and a dedicated
  user.
- Uncomment the `pool` / `pool_sub` go2rtc streams and the `pool` camera
  block.
- Set `FRIGATE_CAM_POOL_HOST` in `.env`.
