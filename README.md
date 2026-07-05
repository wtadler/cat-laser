# Robotic Cat Laser

<img src="images/assembled-with-cat.jpeg" alt="Cat and robotic laser" width="400">

An ESP32-powered, 3D-printable robotic cat laser that runs via [ESPHome](https://esphome.io/) and [Home Assistant](https://www.home-assistant.io/), giving your cat(s) a lot of fun and exercise.

**[Thingiverse page](https://www.thingiverse.com/thing:6863123)** for full build instructions, parts list, and 3D print files.

## Home Assistant Dashboard

<img src="images/HA-dash.png" alt="Home Assistant dashboard card" width="400">

## Wiring

[<img src="images/circuit_image.png" alt="Circuit diagram" width="300">](https://app.cirkitdesigner.com/project/23cb8e09-ed7e-4c27-a44b-2206353830df)

## What's in This Repo

| File | Description |
|------|-------------|
| [`esphome-config.yaml`](esphome-config.yaml) | ESPHome firmware config -- flash to your ESP32 |
| [`home-assistant-area-preset-automation.yaml`](home-assistant-area-preset-automation.yaml) | HA automation that syncs area dropdown to servo bounds |
| [`stl/`](stl/) | Printable STL files ([OnShape source](https://cad.onshape.com/documents/48684ca2fe64161dda2e1477/w/76a3e334dc2296efaf973b83/e/fca62197cd7ba9e3b36b3fbe?renderMode=0&uiState=6755b6d7c5bba22640473fb7)) |
