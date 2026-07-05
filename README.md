# Cat Laser

<img src="images/assembled-with-cat.jpeg" alt="Cat investigating the laser assembly" width="400">

An ESP32-powered, 3D-printed cat laser toy that runs autonomously via [ESPHome](https://esphome.io/) and [Home Assistant](https://www.home-assistant.io/). The firmware drives two servos through six cat-like movement patterns (freeze, dart, skitter, circle, waggle, creep) entirely on-device at a 50ms tick rate -- no network dependency during play.

**[Thingiverse page](https://www.thingiverse.com/thing:6863123)** for full build instructions, parts list, and 3D print files.

## Home Assistant Dashboard

![Home Assistant dashboard card](images/HA-dash.png)


## Wiring

[<img src="images/circuit_image.png" alt="Circuit diagram" width="300">](https://app.cirkitdesigner.com/project/23cb8e09-ed7e-4c27-a44b-2206353830df)

## What's in This Repo

| File | Description |
|------|-------------|
| [`esphome-config.yaml`](esphome-config.yaml) | ESPHome firmware config -- flash to your ESP32 |
| [`home-assistant-area-preset-automation.yaml`](home-assistant-area-preset-automation.yaml) | HA automation that syncs area dropdown to servo bounds |
| [`stl/`](stl/) | Printable STL files ([OnShape source](https://cad.onshape.com/documents/48684ca2fe64161dda2e1477/w/76a3e334dc2296efaf973b83/e/fca62197cd7ba9e3b36b3fbe?renderMode=0&uiState=6755b6d7c5bba22640473fb7)) |