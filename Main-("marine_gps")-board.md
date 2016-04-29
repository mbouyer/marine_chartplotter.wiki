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

## audio
The A20 has a stereo headphone output. Here the two output are mixed, and
input to a mono amplifier which can drive a small speacker. This is mainly
for alarms, so it doesn't need HIFI quality.

## NMEA0183
This part connects with the GPS module (3.3V TTL serial), the DSC/AIS VHS
(RS422) and the A20 serial ports (3.3V TTL serial).
The GPS will take input from the A20. The AIS output will go to the A20.
The VHS's GPS input can be directly from the GPS module, or from the A20.
This is controlled by the RS422_CPU_TXRQ signal, from a GPIO of the A20.
The intent is that the GPS module will always be powered, so that the VHF
can get and display position informations even if the A20 is off.
We need buffers so that no voltage is applied to the A20 inputs when it's off.

## CAN
The A20 has a CAN module, here we add a CAN transiever. This will be used
to connect to a CAN bus eventually.

Here are images of the manufactured PCB:
[[https://github.com/mbouyer/marine_chartplotter/blob/master/hardware/images/main_front.jpg|alt=main front|500px|link=https://github.com/mbouyer/marine_chartplotter/blob/master/hardware/images/main_front.jpg]]
[[https://github.com/mbouyer/marine_chartplotter/blob/master/hardware/images/main_back.jpg|alt=main back|500px|link=https://github.com/mbouyer/marine_chartplotter/blob/master/hardware/images/main_back.jpg]]
