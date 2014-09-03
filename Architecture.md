# Achitectural overview of Lintilla
## Components
### Overview
![lintilla-components-overview](pictures/lintilla-components-overview.png)

### Details

Component | Submodule | Code Module Path
--------- | --------- | ----------------
[CmdHandler Component](Lintilla-Command-Handler-Component) | no | [lib/prod/lintilla_cmdhandler](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/lintilla_cmdhandler)
Lintilla Inventory Mgmt Component | no | [lib/prod/lintilla_ivm](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/lintilla_ivm)
[Lintilla Man Machine I/F](Lintilla MMI) | no | [lib/prod/lintilla_mmi](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/lintilla_mmi)
Lintilla Position Tracking | no | [lib/prod/lintilla_positiontracking](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/lintilla_positiontracking)
Lintilla Traction Component | no | [lib/prod/traction](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/traction)
Lintilla Adapter Implementations | no | [lib/prod/sockets](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/prod/sockets)
[Arduino Utils: Timer](https://github.com/dniklaus/arduino-utils-timer/wiki/Timer) | yes | [lib/plat/timer](https://github.com/dniklaus/arduino-utils-timer)
Arduino Utils: Blanking | yes | [lib/plat/blanking](https://github.com/dniklaus/arduino-utils-blanking)
[NewPing Library](http://code.google.com/p/arduino-new-ping/)| no | [lib/plat/NewPing](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/plat/NewPing_v1.5/NewPing)
[Battery Component](Battery-Component) | no | [lib/comp/battery](https://github.com/ERNICommunity/lintilla-embedded/tree/master/lib/comp/Battery)
DC Motor PWM Driver | yes | [lib/comp/motorpwm](https://github.com/dniklaus/arduino-driver-motorpwm)
Arduino Driver: Ultrasonic Ranging | yes | [lib/comp/ultrasonicranging](https://github.com/dniklaus/arduino-driver-ultrasonicranging)
Arduino Driver: LCD Keypad | yes | [lib/comp/lcdkeypad](https://github.com/dniklaus/arduino-display-lcdkeypad)
Inventory Mgmt Component | yes | [lib/comp/ivm](https://github.com/dniklaus/arduino-utils-ivm)
[Arduino Driver: Adafruit CC3000 WiFi](https://learn.adafruit.com/adafruit-cc3000-wifi/cc3000-library-software) | yes | [lib/comp/Adafruit_CC3000](https://github.com/adafruit/Adafruit_CC3000_Library)
[Arduino PID Component](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/) | yes | [lib/comp/PID](https://github.com/ERNICommunity/Arduino-PID-Library)
