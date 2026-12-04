Writing the Discovery for Your Tuner:

Unlike the Icom AH-4—which requires asserting START to provoke a pseudo-tune handshake and monitoring KEY for a 300 ms low pulse followed by a 70 ms reset pulse—a simple standalone tuner like the N7DDC ATU-100 does not respond to a start pulse unless RF power (typically > 5W) is simultaneously applied.
Instead, the ATU-[1](https://hamoperator.com/HF/AH-4_Design_and_Operation.pdf#page=6)00 simplifies discovery:
1. Hardware Pull-Up Detection: When powered on and idle, the ATU-100's active-low /Tx_req output (RA6 on Extended boards, RA3 on Mini boards) holds the line HIGH (+5V).
[2](https://hamoperator.com/HF/AH-4_Design_and_Operation.pdf#page=7). Pico Input Configuration: By configuring the Pico's sensing pin (ATU_TX_REQ) with an internal pull-down (gpio_pull_down), an unconnected or unpowered tuner will reliably read 0 (LOW), while a connected and powered ATU-100 will pull the line 1 (HIGH).
3. Non-Blocking Startup Check: After a brief settling delay (100 ms) to allow the ATU-100's PIC16F1938 to boot, the discovery state machine simply reads ATU_TX_REQ. If it reads 1, tuner_present is set to 1 without needing to pulse the TUNE line or cycle the relays.

Key Hardware & Logic Notes for Your Documentation

• Inverting Transistor Reminder: In your IcomAh4() code, gpio_put(AH4_START, 1) drives an open-collector transistor on the N2ADR IO Board to pull the AH-4's START line to GND. The same hardware applies to ATU_START—setting the Pico GPIO to 1 pulls the ATU-100's RB0 (TUNE) pin to GND.
• Why gpio_pull_down(ATU_TX_REQ) is Essential: On the AH-4, KEY is pulled up to 13.8V on the radio side and tested actively with a pulse. On the ATU-100, /Tx_req is driven directly by a push-pull CMOS output on the PIC16F1938 (RA6/RA3). Enabling gpio_pull_down(ATU_TX_REQ) in setup() guarantees the pin won't float high when the tuner cable is unplugged.

Hardware Interfacing & Level Shifting (N2ADR IO Board to ATU-100)

Because the ATU-100 operates at 5V TTL logic while the Raspberry Pi Pico uses 3.3V GPIO levels, the two control lines must be interfaced safely:
1. Start Line (ATU_START -> ATU-100 RB0 / TUNE pad):
	• Connect to one of the N2ADR IO Board's open-drain outputs (e.g., J6 OD1/OD2).
	• Because it is open-drain, the ATU-100's 5V pull-up will not back-feed the Pico. Driving the Pico output HIGH pulls the ATU-100 TUNE line to GND.
2. Transmit Request Line (ATU-100 RA6 /Tx_req -> ATU_TX_REQ Pico Input):
	• Do not connect the ATU-100's 5V /Tx_req pin directly to a raw Pico GPIO pin, as RP2040 GPIOs are not 5V-tolerant when unpowered or driven above 3.6V.
	• If using an unprotected input pin on J6, add a simple two-resistor voltage divider (10 kΩ series from ATU-100 RA6 to the Pico pin, and 18 kΩ or 20 kΩ from the Pico pin to GND). This scales the 5V idle signal down to ~3.2V–3.3V while naturally pulling the pin LOW (0V) if the tuner is disconnected or powered off.
	• In your Pico setup() initialization, configure the input pin with its internal pull-down enabled as a backup:cpp
gpio_init(ATU_TX_REQ);
gpio_set_dir(ATU_TX_REQ, GPIO_IN);
gpio_pull_down(ATU_TX_REQ);   // Ensures discovery reads 0 when tuner