
Interfacing an Antenna Tuner to the N2ADR IO Board (Hermes-Lite 2)


1. Tuner Discovery Overview

Some SDR software packages, such as SDRoxide, require a tuner discovery routine because they support multiple tuner models and adapt their user interface to match the active hardware. In particular, SDRoxide supports tuners like the FlexRadio ATU, which generates its own tuning RF internally rather than requesting a carrier from the SDR software.
In contrast, SDR applications such as Quisk or piHPSDR assume a tuner is present and do not require discovery—though including a discovery routine in your Raspberry Pi Pico firmware will not cause any conflict.
In the N2ADR IO Board firmware:
• tuner_present is initialized to 0xFF (untested) at power-up and updated by the non-blocking discovery routine to 1 (present) or 0 (absent).
• The host software can interrogate tuner presence at any time by writing 0x03 to REG_ANTENNA_TUNER and reading REG_FAULT (0x01 = present, 0x02 = absent).

2. Writing Discovery & Control for a Simple Tuner (N7DDC ATU-100)

Unlike the Icom AH-4—which requires pulsing START to provoke a 300 ms KEY handshake followed by a 70 ms reset pulse—a standalone tuner like the N7DDC ATU-100 does not respond to a start pulse unless RF power (default > 5W) is simultaneously applied.
Instead, the ATU-100 provides a straightforward 5V TTL status line (/Tx_req) that enables passive hardware discovery and a simple two-wire tuning handshake.

Hardware Connections & Level Shifting

Because the ATU-100 uses 5V TTL logic while the Raspberry Pi Pico operates at 3.3V, ensure the signals are properly buffered:

Signal Function	ATU-100 Pin (PIC16F1938)	N2ADR IO Board / Pico	Electrical & Level-Shifting Notes
Start / Reset (ATU_START)	RB0 (Pin 21 / TUNE pad)	Open-collector output (e.g., J6 OD1/OD2)	Active Low. Setting the Pico GPIO HIGH drives the open-drain transistor to pull RB0 to GND.
Tx Request (/Tx_req -> ATU_TX_REQ)	RA6 (Pin 10, Extended) or RA3 (Pin 5, Mini)	Pico GPIO input (with gpio_pull_down)	Active Low (5V idle, 0V tuning). Use a voltage divider (10 kΩ series from ATU-100, 18 kΩ–20 kΩ to GND) to scale 5V down to ~3.3V and prevent floating inputs.
Ground	GND	GND (J6)	Common ground reference required.

In your Pico setup() initialization, enable the internal pull-down on the sensing pin as a safeguard:
cpp
gpio_init(ATU_TX_REQ);
gpio_set_dir(ATU_TX_REQ, GPIO_IN);
gpio_pull_down(ATU_TX_REQ);   // Ensures discovery reads 0 when the tuner is disconnected
Use code with caution.

3. How the ATU-100 Discovery & State Machine Work


Power-Up Discovery (tuner_present == 0xFF)

1. Settling (PRESENCE_SETTLING): Waits 100 ms after power-up so the ATU-100's PIC16F1938 microcontroller finishes booting.
2. Pull-Up Check (PRESENCE_CHECK): Reads ATU_TX_REQ. When powered and idle, the ATU-100 holds /Tx_req HIGH (+5V). If the Pico reads 1, tuner_present is set to 1; if the tuner is unplugged or unpowered, the pull-down holds the line at 0 and tuner_present is set to 0.

Tuning & Bypass State Machine (REG_ANTENNA_TUNER)

The ATU-100 differentiates between a Reset/Bypass (< 250 ms pulse) and a Tune (> 250 ms pulse) based solely on how long RB0 (TUNE) is held low:
• Host Writes 1 (Tune Request):
	1. Verifies ATU_TX_REQ is HIGH (aborts with 0xFA if LOW).
	2. Asserts ATU_START for 300 ms (> 250 ms threshold), then releases it.
	3. Waits up to 600 ms for the ATU-100 to pull /Tx_req LOW (aborts with 0xFB on timeout).
	4. Sets REG_ANTENNA_TUNER = 0xEE to instruct the SDR software to transmit a continuous CW carrier (> 5W).
	5. Monitors /Tx_req until it returns HIGH (indicating tuning is complete or aborted), pulls GPIO05_OD1 (CN8) low for 60 ms to inhibit TX in piHPSDR while the host unkeys, and writes 0x00 (success) to REG_ANTENNA_TUNER.
• Host Writes 2 (Reset / Bypass):
	• Asserts ATU_START for 100 ms (< 250 ms), clearing all L/C relays in the ATU-100 before returning 0x00.
• Timeout Safety:
	• If any active tuning state exceeds 4000 ms, ATU_START is released, the state machine resets, and 0xFD is reported to the host.

| Signal Function | ATU-100 Pin (PIC16F1938) | N2ADR IO Board / Pico | Electrical & Jumper Notes |
| --- | --- | --- | --- |
| **Start / Reset (`ATU_START`)** | `RB0` (Pin 21 / `TUNE` pad) | Jumperable 5V TTL / Open-Collector output (e.g., `J6`) | **Active Low.** Configure the board's output jumper for **5V TTL** (or open-collector). Setting `ATU_START` to `1` pulls `RB0` to `GND`. |
| **Tx Request (`/Tx_req` -> `ATU_TX_REQ`)** | `RA6` (Pin 10, Extended) or `RA3` (Pin 5, Mini) | Protected Analog/Digital Input (rated up to 28V) | **Active Low (5V idle, 0V tuning).** Connects directly to the protected input; enable `gpio_pull_down(ATU_TX_REQ)` on the Pico so an unplugged tuner reads `0`. |
| **Ground** | `GND` | `GND` (`J6`) | Common ground reference required. |
