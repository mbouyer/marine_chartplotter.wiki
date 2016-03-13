This board will interfaces to the Lime2 board through two 40pin 1.27mm
connectors. Not all signals are used, unused one are routed to pin headers
for future use. The different blocks are described below.
## power
This will be connected to the +12V battery and provide different voltages
to various parts. There is actually two 12V inputs: one from the main boat
supply, which is controlled by the main battery switch. The other one
is directly from the battery (not controlled by the main switch) and will
provide a backup voltage for RTC clock. Both inputs are protected by
fuses and TVS diodes.

The board uses a PIC18F25K22 (why a PIC18F25K22 ? because I had one)
to control power supplies. It will also be connected to the Lime2's I2C
and provide RTC (emulating a DS1672) and a few other functions
(battery voltage monitoring, temperature, power switch clicks, ...).
It will drive the LCD backlight PWM: the backlight PWM is also connected to
the A20 but to a GPIO, not PWM0 or PWM1.
So the A20 would need to do PWM in software, which is not so cheap.
I prefer to use the PIC's hardware PWM for this.

The PIC18F25K22 has a 32768Hz cristal for the SOSC, so that a low power
timer can be used as TOD clock. It is powered from the +12V permanent input,
though a LDO regulator.

The PIC18F25K22 monitors the power button, and also drives its red/green led.
It controls two buck converted: one which provides +5V to the LIME2 board,
and one which provides +3.6V to other parts of the board (GPS and interfaces).
