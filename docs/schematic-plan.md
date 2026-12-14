# Kinemo v1 — Schematic plan

Main board: 50 × 50 mm, 2-layer, 1.6 mm, assembled by JLCPCB (PCBA). Hand-soldering the IMU (LGA-14, 0.5 mm pitch) is not realistic, so use PCBA for the main board.

## Block diagram

```
USB-C ──► ESD ──► VBUS ──┬──► MCP73831 charger ──► LiPo (JST-PH)
                         │                            │
                         └──► Schottky ──┐   P-FET ◄──┘   (load sharing)
                                         ▼
                                       VSYS (3.0–5 V) ──► AP2112K-3.3 ──► 3V3
                                         │
                                         └──► SK6812 LEDs

3V3 ──► ESP32-S3-WROOM-1-N8 ── SPI3 ──► ICM-42688-P IMU
                            ── SPI2 ──► GC9A01 round LCD (module, 7-pin header)
                            ── PWM  ──► NPN ──► MLT-8530 buzzer
                            ── GPIO ◄── DRV5032 Hall (wheel-plate detect)
                            ── PCNT ◄── pogo pin ◄── DRV5033 on wheel plate
                            ── ADC  ◄── VBAT divider
                            ── USB  ◄── native USB (programming + BLE app later)
```

## Pin map (ESP32-S3-WROOM-1-N8)

The N8 has quad flash and no PSRAM. GPIO26–32 are taken by flash. Strapping pins 3, 45 and 46 are left unused.

| GPIO | Net | Notes |
|---|---|---|
| 0 | BOOT | Tactile switch to GND (strapping pin, 10k pull-up internal) |
| 1 | SW_USER | Side button. RTC pin, wakes from deep sleep |
| 2 | HALL_MODE | DRV5032 output. RTC pin, wakes when wheels are clipped on |
| 4 | LCD_SCK | SPI2 |
| 5 | LCD_MOSI | SPI2 |
| 6 | LCD_CS | |
| 7 | LCD_DC | |
| 8 | WHEEL_ENC | Pulse counter (PCNT), 10k pull-up |
| 9 | VBAT_SENSE | ADC1_CH8. 100k/100k divider + 100 nF |
| 10 | IMU_CS | SPI3 |
| 11 | IMU_MOSI | SPI3 |
| 12 | IMU_SCK | SPI3, up to 24 MHz |
| 13 | IMU_MISO | SPI3 |
| 14 | IMU_INT1 | Data-ready / free-fall interrupt |
| 15 | LCD_RST | |
| 16 | LCD_BL | Backlight, LEDC PWM |
| 17 | BUZZER | LEDC PWM about 2.7 kHz into NPN base (1k) |
| 18 | LED_DATA | 2× SK6812MINI-E for the top light strip |
| 19 / 20 | USB D− / D+ | Native USB, via USBLC6-2SC6 |
| 21 | CHG_STAT | MCP73831 STAT, 10k pull-up |
| 43 / 44 | UART TX / RX | Test pads only |
| 47 / 48 | EXP_SDA / EXP_SCL | 6-pin expansion pads for the v2 projector module |
| EN | RESET | 10k pull-up + 1 µF to GND + reset switch |

## Power

- **Charger:** MCP73831T-2ACI/OT. Set R_PROG = 2.0 kΩ for about 500 mA charge (fine for a 1000 mAh cell). 4.7 µF on input and output.
- **Load sharing:** P-MOSFET (DMG2305UX) from battery to VSYS, gate tied to VBUS with 100k to GND. Schottky (B5819W) from VBUS to VSYS. On USB the board runs from VBUS and the battery charges; unplugged, it runs from the battery.
- **Regulator:** AP2112K-3.3 (600 mA, 55 µA quiescent). 1 µF in, 10 µF + 100 nF out. ESP32-S3 BLE peaks fit comfortably. Wi-Fi isn't needed.
- **Battery:** 1S LiPo with a built-in protection board (PCM). This is required: the board itself has no over-discharge cutoff. JST-PH 2.0 2-pin.
- **Sleep:** no hard power switch. The side button wakes the board from deep sleep. Expected idle draw is about 0.1–0.2 mA, which is months of standby on 1000 mAh. Turn the LCD backlight off and put the IMU in sleep before deep sleep.

## Sensors and I/O

- **IMU:** ICM-42688-P on SPI. Put 100 nF on VDD and VDDIO as close to the pins as possible. Place it **near the board's centre**, away from the buzzer, the mounting holes and board edges (less flex and vibration). Run the accelerometer at ±16 g.
- **Display:** GC9A01 1.28" round module (38 mm OD, 7-pin: VCC, GND, SCL, SDA, DC, CS, RST, plus BL where present). It mounts on a header on the top side of the board. Check your module's pinout before routing.
- **Buzzer:** MLT-8530 magnetic transducer with an MMBT3904 low-side switch and a 1N4148W flyback diode across the buzzer.
- **Mode detect:** DRV5032 low-power omnipolar Hall switch, positioned under the bottom face where the wheel plate's magnet sits.
- **Wheel encoder:** on the wheel plate, not the main board. A DRV5033 reads magnets in one wheel hub. Three pogo contacts connect the plate (3V3, GND, ENC) to pads on the main board's bottom side.
- **LEDs:** 2× SK6812MINI-E (reverse-mount, shining through a PCB cut-out) powered from VSYS, data from GPIO18 through a 33 Ω resistor.
- **Buttons:** BOOT, RESET (both small, internal) and SW_USER (the orange side button).

## Layout rules

- Put the ESP32 module's **antenna at a board edge, over a copper-free keep-out** with nothing under it, and keep the battery and buzzer magnet away from it.
- Use a solid GND pour on the bottom layer. Stitch vias around the IMU.
- Place 4× M2 mounting holes 3 mm in from the corners.
- Put the USB-C connector on the edge that matches the shell's charging side. Its CC1 and CC2 each need **their own 5.1 kΩ to GND**, or USB-C chargers won't supply power.
- Stack inside the shell, top to bottom: LCD module → main PCB → battery → bottom face (Hall sensor and pogo pads). Internal height is about 60 mm, so there's plenty of room.

## Open checks before layout

1. **JLCPCB stock for ICM-42688-P (C1850418).** If it's out of stock, swap to an IMU JLC has in stock, such as BMI270 or LSM6DSOX. The firmware plan doesn't change.
2. Confirm the display module's exact pinout and mounting-hole positions.
3. Confirm the battery's dimensions and that it has a PCM.
