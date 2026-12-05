# Icom AH-4 Antenna Tuner Operation (N2ADR IO Board)

## 1. Overview & Control Architecture
The **Icom AH-4** interfaces with the N2ADR IO Board via a two-wire active-low handshake (`AH4_START` output on `J6`, `AH4_KEY` input on `J8`), 12V DC power, and ground, translating open-collector/12V inverted signaling natively or via opto-couplers. Host-to-tuner commands pass through the Pico's **`REG_ANTENNA_TUNER`** and **`REG_FAULT`** I2C registers. Full firmware implementation details can be referenced directly in [`zl2te_arduino/icom_ah4.ino`](https://github.com/radi8/HL2IOBoard/blob/main/zl2te_arduino/icom_ah4.ino) [1.2.3].

## 2. Power-Up Discovery Routine (`tuner_present == 0xFF`)
Because the AH-4 sleeps its internal processor during receive and opto-coupler pull-ups hold `AH4_KEY` high when disconnected, the Pico performs a non-blocking active startup test [1.2.3]:
1. **Settling (`PRESENCE_SETTLING`):** Waits **100 ms** post-reset [1.2.3].
2. **Pseudo-Tune Trigger (`PRESENCE_IDLE`):** Pulls `AH4_START` low to wake the AH-4 processor [1.2.3].
3. **Handshake Verification (`PRESENCE_WAIT_LOW`):** Monitors `AH4_KEY` for up to **4 seconds**; a connected unit pulls `AH4_KEY` low within ~300 ms (otherwise flagged as absent `0`) [1.2.3].
4. **Completion Wait (`PRESENCE_WAIT_HIGH`):** Waits up to **5 seconds** for `AH4_KEY` to return high before releasing `AH4_START` [1.2.3].
5. **Initial Bypass (`PRESENCE_INITIAL_BYPASS`):** Applies a **70 ms** pulse on `AH4_START` to set straight-through bypass mode and marks `tuner_present = 1` [1.2.3].

## 3. Host Control & Tuning State Machine (`REG_ANTENNA_TUNER`)
The idle polling loop reacts to commands written to `REG_ANTENNA_TUNER` [1.2.3]:
* **Command `3` (Presence Query):** Reports AH-4 status (`0x01` present, `0x02` absent) in `REG_FAULT` [1.2.3].
* **Command `2` (Bypass / Reset):** Issues a **70 ms** pulse on `AH4_START` to reset the unit and route RF straight through (`0x00`) [1.2.3].
* **Command `1` (Full Auto-Tune Sequence):**
  1. *Pre-Flight (`State 1`):* Aborts with `0xFA` if `AH4_KEY` is already low [1.2.3].
  2. *Wait for Tuner (`State 5`):* Waits up to **600 ms** for `AH4_KEY` to go low, then writes **`0xEE`** to prompt the SDR for a 5W–15W CW carrier (or aborts with `0xFB` on timeout) [1.2.3].
  3. *Release Start (`State 6`):* Holds `AH4_START` for **250 ms** after `AH4_KEY` drops, then releases it while matching occurs [1.2.3].
  4. *Completion & TX Inhibit (`State 7`):* When `AH4_KEY` goes high, sets `REG_ANTENNA_TUNER` to `0x08` and pulses **`GPIO05_OD1` (`CN8`) LOW** to force a hardware TX inhibit for piHPSDR [1.2.3].
  5. *Post-Tune Error Window (`State 8`):* Samples `AH4_KEY` 60 ms after a 200 ms low pulse window to catch match failures (`0xFC`) or confirm success (`0x00`), releasing `CN8` [1.2.3].

## 4. Safety Timeouts & Status Register Summary
A 4000 ms global watchdog aborts active states and writes **`0xFD`** to `REG_ANTENNA_TUNER` upon timeout [1.2.3].

| Register Value (`REG_ANTENNA_TUNER`) | Direction | Meaning |
| --- | --- | --- |
| `0x01` / `0x02` / `0x03` | Host -> Pico | Start Tune (`1`), Bypass/Reset (`2`), Query Tuner Presence (`3`) [1.2.3] |
| `0x00` | Pico -> Host | Idle / Operation completed successfully [1.2.3] |
| `0x04`–`0x08` | Pico -> Host | Active state machine step in progress (`0x08` triggers `CN8` TX inhibit for piHPSDR) [1.2.3] |
| `0xEE` | Pico -> Host | **Transmit RF Request:** AH-4 is ready; send 5W–15W CW carrier [1.2.3] |
| `0xFA` | Pico -> Host | **Error:** `AH4_KEY` was already LOW before tune start [1.2.3] |
| `0xFB` | Pico -> Host | **Error:** Timeout waiting for AH-4 to assert `AH4_KEY` (600 ms) [1.2.3] |
| `0xFC` | Pico -> Host | **Error:** AH-4 signaled a failed tune (200 ms low error pulse on `AH4_KEY`) [1.2.3] |
| `0xFD` | Pico -> Host | **Error:** Global safety timeout exceeded (4000 ms) [1.2.3] |
