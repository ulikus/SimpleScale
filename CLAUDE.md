# CLAUDE.md — SimpleScale

## Project Overview

SimpleScale is a fully 3D-printable Arduino-based digital scale. It combines embedded firmware, a circuit schematic, and CAD/STL files for the enclosure. The project was authored by Damian Schneider in 2017 and is dual-licensed: firmware under MIT, hardware design and photos under CC-BY-SA 4.0.

More info: https://bashtelorofscience.wordpress.com/

---

## Repository Structure

```
SimpleScale/
├── Arduino Sketch/
│   └── simple_scale/
│       ├── simple_scale.ino   # Main sketch: initialization, main loop, running average filter
│       ├── battery.ino        # Battery voltage reading and OLED battery indicator
│       └── display.ino        # Weight display rendering with adaptive font sizing
├── images/                    # CAD screenshots and physical photos of the assembled scale
├── simple scale connections.fzz   # Fritzing circuit diagram (ZIP format)
├── simple scale connections.pdf   # Exported PDF schematic
├── simplescale base.stl       # 3D-printable base enclosure
├── simplescale top.stl        # 3D-printable top cover
├── README.md
└── CLAUDE.md                  # This file
```

---

## Firmware Architecture

The firmware is split across three `.ino` files. Arduino treats all `.ino` files in the same directory as a single compilation unit — they share the same global scope and do not need explicit includes between them.

### `simple_scale.ino` — Main Sketch

- **Entry point** with `setup()` and `loop()`
- Initializes HX711 load cell sensor via the `Q2HX711` library on pins `A1` (data) and `A2` (clock)
- Initializes the SSD1306 OLED (128×64) at I2C address `0x3C`, 400 kHz fast mode
- Implements a **50-sample running average** (`LM_SIZE = 50`) to smooth sensor readings
- On startup, pre-fills the filter with 10 real sensor readings to avoid startup transients
- **Rapid-change detection**: if consecutive readings differ by more than 700 raw units (~0.3g), the buffer is immediately flushed with the new value so the display catches up fast
- **Calibration factor**: `scaling = 0.0004344` — adjustable using the formula:
  ```
  scaling_new = current_scaling * actual_weight / displayed_weight
  ```
- **Tare**: reading pin 2 (active-low, pull-up enabled via `digitalWrite(2, HIGH)`). Sets `initialmeasurement` to the current running average
- Serial output at **115200 baud** — prints weight in grams to 2 decimal places every loop

### `battery.ino` — Battery Monitoring

- `readBatteryVoltage()`: reads analog pin 6 using the ATmega's **internal 1.1V reference** through a 100k/10k voltage divider. Returns voltage × 100 (integer, unit: 10mV)
- `displayBattery()`: applies an exponential moving average (`α = 0.2`) to the raw voltage and draws a 10-segment battery icon at the top-right of the OLED
- Voltage thresholds: **3.75V = empty**, **4.05V = full** (mapped to 0–10 display lines)
- The circuit stops operating at ~3.8V input due to LDO dropout

### `display.ino` — Weight Rendering

- `displayweight(float weight_in_g)`: renders the weight using adaptive font sizing:
  - **Overload** (`> 1500g` or `< -1000g`): shows "OVER- / LOAD!" in large font
  - **1000g–1500g or < -100g**: uses `FreeSansBold12pt7b` to fit larger/negative numbers
  - **All other values**: uses `FreeSansBold18pt7b` (largest font)
- Weight is formatted with `dtostrf()` to a 6-character field, 2 decimal places, followed by the unit `g`

---

## Hardware Pin Map

| Pin  | Function                              |
|------|---------------------------------------|
| A1   | HX711 data                            |
| A2   | HX711 clock                           |
| A6   | Battery voltage (analog read)         |
| 2    | Tare button (active-low, pull-up)     |
| 13   | Wired to display GND (driven LOW)     |
| SDA/SCL | I2C bus for SSD1306 OLED          |

---

## Required Arduino Libraries

Install via Arduino Library Manager or manually:

| Library               | Purpose                                  |
|-----------------------|------------------------------------------|
| `Q2HX711`             | HX711 load cell amplifier interface      |
| `Adafruit_GFX`        | Core graphics library                    |
| `Adafruit_SSD1306`    | SSD1306 OLED driver                      |
| `Wire` (built-in)     | I2C communication                        |

Font headers (bundled with `Adafruit_GFX`):
- `FreeSans9pt7b`, `FreeSans12pt7b`, `FreeSans18pt7b`
- `FreeSansBold12pt7b`, `FreeSansBold18pt7b`, `FreeSansBoldOblique12pt7b`
- `FreeMonoBold12pt7b`

**Important**: `Adafruit_SSD1306.h` must be configured for 128×64 display height. The sketch enforces this with a `#error` directive at compile time.

---

## Building and Flashing

There is no automated build system. Use the **Arduino IDE**:

1. Open `Arduino Sketch/simple_scale/simple_scale.ino` — the IDE will automatically include `battery.ino` and `display.ino`
2. Install all required libraries listed above
3. Select the correct board (ATmega328-based Arduino)
4. Select the correct serial port
5. Click Upload

Serial monitor at **115200 baud** will show live weight readings.

---

## Calibration

The calibration constant in `simple_scale.ino:39` is:

```cpp
const double scaling = 0.0004344;
```

To recalibrate with a known weight:

```
scaling_new = current_scaling × (actual_weight_g / displayed_weight_g)
```

Update the constant and reflash.

---

## Testing

There is no automated test suite — this is an embedded hardware project. Testing is manual:

1. Flash firmware to the target board
2. Verify serial output shows plausible weight readings at rest
3. Place a known reference weight and verify accuracy
4. Press the tare button and confirm weight resets to ~0.00g
5. Check battery indicator updates correctly

---

## Non-Firmware Assets

| File | Description |
|------|-------------|
| `simple scale connections.fzz` | Fritzing project (circuit schematic + PCB layout) |
| `simple scale connections.pdf` | Exported schematic (human-readable) |
| `simplescale base.stl` | 3D print: lower enclosure |
| `simplescale top.stl` | 3D print: upper cover |
| `images/` | CAD renders and build photos |

---

## Code Conventions

- All source files carry the MIT license header
- Comments are mostly in English; one German comment exists (`linienabstand` = line spacing) on line 19 of `simple_scale.ino`
- No automated formatter or linter is configured
- Global state (running average buffer, `initialmeasurement`, `reading`, `lastreading`) lives in `simple_scale.ino`
- Battery voltage smoothing state (`static float voltage`) is local to `displayBattery()` in `battery.ino`
- `display` (the `Adafruit_SSD1306` object) is declared globally in `simple_scale.ino` and used across all three files without re-declaration — this is the standard Arduino multi-file pattern

---

## License

- **Firmware** (`Arduino Sketch/`): MIT License © 2017 Damian Schneider
- **Hardware design and photos**: Creative Commons CC-BY-SA 4.0
