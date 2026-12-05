
# N7DDC ATU-100 Antenna Tuner Operation (N2ADR IO Board)

**Firmware Source:** `zl2te_arduino/atu_100.ino` *[(N7DDC ATU-100 Tuner Source Code)](https://github.com/radi8/HL2IOBoard/blob/main/zl2te_arduino/N7DDC_ATU)*

---
In your Pico `setup()` initialization, enable the internal pull-down on the sensing pin:

```cpp
gpio_init(ATU_TX_REQ);
gpio_set_dir(ATU_TX_REQ, GPIO_IN);
gpio_pull_down(ATU_TX_REQ);   // Ensures discovery reads 0 when the tuner is disconnected
```

## 1. Overview & Control Architecture
The **N7DDC ATU-100** connects to the N2ADR IO Board using two 5V TTL lines (`ATU_START` and `ATU_TX_REQ`) and a common ground, utilizing pulse duration on `RB0` (`TUNE`) to choose between a relay reset (`< 250 ms`) and a tuning cycle (`> 250 ms`). Commands are processed via the Pico's `REG_ANTENNA_TUNER` and `REG_FAULT` I2C registers (see [Tuner Discovery & SDR Software Integration](Tuner-Discovery)).

### Hardware Connections & Jumper Configuration
| Signal Function | ATU-100 Pin (PIC16F1938) | N2ADR IO Board / Pico | Electrical & Jumper Notes |
| --- | --- | --- | --- |
| **Start / Reset (`ATU_START`)** | `RB0` (Pin 21 / `TUNE` pad) | Jumperable 5V TTL / Open-Collector output (`J4` / `J6`) | **Active Low.** Configure output jumper for **5V TTL** or open-collector (`J6`). |
| **Tx Request (`/Tx_req` -> `ATU_TX_REQ`)** | `RA6` (Pin 10) or `RA3` (Pin 5) | Protected logic input (`J8`, up to 28V) | **Active Low (5V idle, 0V tuning).** Enable `gpio_pull_down(ATU_TX_REQ)`. |
| **Ground** | `GND` | `GND` (`J6` / `J8`) | Common ground reference. |

---

## 2. Power-Up Discovery Routine (`tuner_present == 0xFF`)
1. **Settling (`PRESENCE_SETTLING`):** Waits **100 ms** for the ATU-100 microcontroller to boot.
2. **Pull-Up Check (`PRESENCE_CHECK`):** Reads `ATU_TX_REQ`. A `1` (HIGH) confirms the tuner and sets `tuner_present = 1`; a `0` (LOW) sets `tuner_present = 0`.

---

## 3. Host Control & Tuning State Machine (`REG_ANTENNA_TUNER`)
* **Command `3` (Presence Query):** Reports presence (`0x01` present, `0x02` absent) in `REG_FAULT`.
* **Command `2` (Reset / Bypass):** Asserts `ATU_START` for **100 ms** to clear relays (`0x00`).
* **Command `1` (Full Auto-Tune Sequence):**
  1. *Pre-Flight Check (`State 1`):* Aborts with `0xFA` if `ATU_TX_REQ` is already `LOW`.
  2. *Trigger Tune (`State 5`):* Asserts `ATU_START` for **300 ms**.
  3. *Wait for Tuner Ready (`State 6`):* Waits up to **600 ms** for `/Tx_req` to go `LOW`, then writes **`0xEE`** to `REG_ANTENNA_TUNER` requesting a CW carrier (**> 5W**). Aborts with `0xFB` on timeout.
  4. *Completion & TX Inhibit (`State 7` & `State 8`):* Monitors `/Tx_req` until `HIGH`, updates `REG_ANTENNA_TUNER` (`0x08`), and pulses **`GPIO05_OD1` (`CN8`) LOW for 60 ms** for **piHPSDR** TX inhibit. Writes `0x00`.

---

## 4. Safety Timeouts & Status Register Summary
A 4000 ms global watchdog resets active states and reports **`0xFD`** if exceeded. For a complete mapping of register values (`0x01` through `0xFD`), refer to the full register documentation in the reference repository.
