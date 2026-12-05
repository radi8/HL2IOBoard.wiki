# Tuner Discovery & SDR Software Integration

## Overview
Some SDR software packages, such as [SDRoxide](https://sdroxide.com/), require a tuner discovery routine because they support multiple tuner architectures and adapt their user interface to match the active hardware. For example, SDRoxide supports tuners like the FlexRadio ATU, which generates its own tuning RF internally and does not require a tuning carrier from the SDR software.

In contrast, SDR applications such as **Quisk** or **piHPSDR** assume an external tuner is present and do not require discovery—though including a discovery routine in your Raspberry Pi Pico firmware will not cause any conflict.

In the N2ADR IO Board firmware:
* **`tuner_present`** is initialized to `0xFF` (untested) at power-up and updated by a non-blocking startup routine to `1` (present) or `0` (absent).
* Host software can query tuner presence at any time by writing `0x03` to `REG_ANTENNA_TUNER` and reading `REG_FAULT` (`0x01` = tuner present, `0x02` = no tuner detected).

---

## Discovery Methods by Tuner Type

Because different antenna tuners manage idle power and control lines differently, the Pico firmware should be programmed to use one of two discovery strategies at boot:

### 1. Passive Pull-Up Detection (e.g., N7DDC ATU-100)
Simple standalone tuners that keep their microcontroller powered on while idle hold their status output (`/Tx_req`) at **HIGH (+5V)** until a tune cycle begins:

* Connect the tuner's `/Tx_req` line (`RA6` on ATU-100 Extended boards, or `RA3` on Mini boards) to one of the N2ADR IO Board's 28V-protected logic inputs (`J8`).
* Enable the internal pull-down (`gpio_pull_down`) on that Pico GPIO pin so an unplugged or unpowered tuner reliably reads `0` (LOW).
* After a brief `100 ms` power-up settling delay, the Pico samples the input: a **HIGH (`1`)** reading confirms the tuner is connected and sets `tuner_present = 1`, while **LOW (`0`)** sets `tuner_present = 0`.

### 2. Active Handshake Detection (e.g., Icom AH-4)
Tuners that shut down their internal microprocessor during receive to eliminate digital noise cannot be detected passively. Instead, the Pico performs a brief non-blocking handshake at power-up:

1. **Trigger:** Asserts the open-collector `START` output (`J6`) to wake the tuner's processor.
2. **Verify Response:** Monitors the protected `KEY` input (`J8`) for a low pulse (occurring roughly `300 ms` after `START` is asserted). If no response arrives within the timeout window, `tuner_present` is set to `0`.
3. **Reset to Bypass:** Once `KEY` returns high, the Pico releases `START` and sends a short `70 ms` reset pulse to place the tuner into straight-through bypass before setting `tuner_present = 1`.

---

## Related Tuner Pages
* [Icom AH-4 Antenna Tuner](Icom-AH-4-Antenna-Tuner) — Full state machine, error pulses, and `CN8` TX-inhibit timing.
* [N7DDC ATU-100 Antenna Tuner](N7DDC-ATU-100-Antenna-Tuner) — Wiring, `J6`/`J8` pin assignments, and tuning state machine.
