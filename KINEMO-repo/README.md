<p align="center">
  <img src="docs/brand/kinemo-logo.svg" alt="Kinemo" width="420">
</p>

Kinemo is a 6.5 cm sensor cube for physics demos. Throw it vertically and it measures launch speed, peak height and flight time with an IMU, and beeps at the top of the throw. Attach the wheels and a round display on top shows velocity, acceleration and distance.

<p align="center">
  <img src="docs/renders/hero.png" alt="Kinemo concept render" width="640">
</p>

> **Status:** design phase. The renders are concept visuals made in Blender. The PCB, enclosure CAD and firmware are in progress.

## Features (v1)

- **Throw mode:** IMU-based free-fall detection, launch velocity from the push phase, apex prediction (t = v₀/g, h = v₀²/2g), and a buzzer at the apex.
- **Rolling mode:** the clip-on wheel plate has a magnetic wheel encoder for drift-free distance. The 1.28" round LCD shows v, a and d live.
- **Mode detection:** a magnet in the wheel plate and a Hall sensor in the cube switch modes automatically.
- **Rugged shell:** two-part 3D-printed body with TPU corner bumpers and a recessed USB-C port.
- **Phone link:** BLE streaming to a web app for graphs and data export.

Planned for v2: a downward-facing micro-projector for throw mode.

## Hardware

| Part | Choice |
|---|---|
| MCU | ESP32-S3 module |
| IMU | ICM-42688-P (±16 g, 6-axis) |
| Display | 1.28" round GC9A01 LCD |
| Power | 1S LiPo + charger IC, USB-C |
| Other | Piezo buzzer, Hall sensor, power button |

The full BOM with costs will be in [`bom/`](bom/) once the schematic is done.

## Repository layout

```
cad/        Enclosure CAD (Fusion 360 STEP/STL). concept/ holds the Blender concept model
pcb/        KiCad schematic and PCB
firmware/   ESP32-S3 firmware
bom/        Bill of materials
docs/       Renders, brand assets, build notes
```

## Renders

| Top display (rolling mode) | Bottom |
|---|---|
| ![Top](docs/renders/top-screen.png) | ![Bottom](docs/renders/bottom.png) |

## License

Hardware and software released under the MIT License. See [LICENSE](LICENSE).
