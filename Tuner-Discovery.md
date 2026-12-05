# Tuner Discovery & SDR Software Integration

## 1. SDR Software Behavior & Discovery
SDR consoles handle N2ADR IO Board tuner registers (`REG_ANTENNA_TUNER`) differently:

* **Quisk:** Assumes a tuner is present without discovery, but monitors `REG_ANTENNA_TUNER` (`0xEE` / `0x00`) to key and unkey the carrier.
* **piHPSDR:** Assumes a tuner is present and ignores discovery. It writes `0x01` to `REG_ANTENNA_TUNER` to start a tune without polling registers. Because piHPSDR does not watch for `0x00` to unkey, the Pico firmware asserts a hardware **TX Inhibit pulse** (`GPIO05_OD1` pulling `CN8` low) upon completion to force return-to-receive.
* **SDRoxide:** Requires startup discovery (`REG_ANTENNA_TUNER = 0x03`), polls registers throughout the cycle (`0xEE` to key, `0x00` to unkey, `>= 0xF0` for faults), and supports independent tuners like the FlexRadio ATU.

Power-up discovery in Pico firmware satisfies SDRoxide while remaining transparent to Quisk and piHPSDR.

---

## 2. Passive vs. Active Discovery (Opto-Coupler Caveat)
Tuner detection depends on the N2ADR IO Board and tuner interface:

### Passive Idle-Level Detection
* Direct connections to protected inputs (`J8`) use internal pull-down configuration (`gpio_pull_down`).
* For instance, the **N7DDC ATU-100** holds `/Tx_req` **HIGH (+5V)** when idle; a disconnected or powered-off unit causes the pull-down to read **LOW** (`0`).

### Active Handshake Detection
Passive high/low checks fail in two scenarios:
1. **Opto-Coupler Isolation:** Pull-up resistors on the IO Board side keep the Pico input reading **HIGH** even when the tuner is unplugged or powered off.
2. **Idle-Off Microprocessors:** Tuners like the **Icom AH-4** power down their internal processor when idle, requiring a trigger before the status line becomes active.

These setups require an **active handshake test**—briefly asserting `START` to provoke a response pulse on `KEY` / `/Tx_req`, followed by a short reset/bypass pulse (`< 100 ms`) to restore a straight-through state.

---

## Related Tuner Pages
* [Icom AH-4 Antenna Tuner](Icom-AH-4-Antenna-Tuner) — Full state machine, error pulses, and `CN8` TX-inhibit timing.
* [N7DDC ATU-100 Antenna Tuner](N7DDC-ATU-100-Antenna-Tuner) — Wiring, `J6`/`J8` pin assignments, and tuning state machine.

---

## 3. Writing the Interface & Tune Sequence for a Simple Tuner (ATU-100)
For a directly connected **N7DDC ATU-100**:
1. **Tuner Start (`TUNE` / `BUTTON`):** Driven by an N2ADR IO Board open-collector output (`J6` or `J4`) wired to **`RB0`** (Pin 21) on the ATU-100.
2. **Transmit Request (`/Tx_req`):** Wired from **`RA6`** (or `RA3` on Mini) to a protected input on **`J8`**.

### Step-by-Step Tune Sequence (`REG_ANTENNA_TUNER = 0x01`)
1. **Initiate Tune:** Pull `TUNE` (`RB0`) **LOW** for **> 250 ms** (e.g., `300 ms`), then release (shorter pulses reset relays).
2. **Verify Tune Active & Request RF:** When the ATU-100 pulls `/Tx_req` **LOW**, write **`0xEE`** to `REG_ANTENNA_TUNER` so polling SDR software keys the transmitter with a CW carrier (**> 5W**).
3. **Complete, Inhibit TX & Unkey:** When `/Tx_req` returns **HIGH**, the Pico firmware:
   * Pulls **`GPIO05_OD1` (`CN8`) LOW** (~60 ms) to force **piHPSDR** back to receive.
   * Writes **`0x00`** to `REG_ANTENNA_TUNER` to unkey polling SDR consoles.
   * Releases `CN8` back to high-impedance mode.
