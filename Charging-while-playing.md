# Test setup 1
* SN30 Pro+
* one USB-C charging cable with data lines
* one Micro USB charging cable without data lines and a Micro USB to USB-C Adapter
* MiSTer and PC(joy.cpl)
* Powerbank

1. First test: Joypad powered up and connected to MiSTEr/PC -> connected Powerbank -> Success. You can play while charging.
2. Second test: Joypad off -> connected Powerbank -> power up Joypad -> Failure. Joypad does not connect via Bluetooth, regardless which cable.

Initial assumption was that it would not work with the USB-C Cable that has data lines, because it might change the connection from Bluetooth to wired connection. 

Conclusion: It works, when Joypad is already powered up and connected via Bluetooth, regardless which cable.

# Test setup 2
* M30 2.4Ghz with it's own 2.4Ghz dongle
* one Micro USB charging cable with data lines
* MiSTer and PC(joy.cpl)
* Powerbank/power plug

1. First test:  Joypad powered up and connected to MiSTEr/PC via 2.4Ghz dongle -> connected Powerbank -> Success. You can play while charging.
2. Second test: Joypad off -> connected Powerbank -> Joypad powers up -> Success, you can play over 2.4Ghz connection while charging.
3. Third test:  Joypad powered up and connected to MiSTER -> plug power cable to PC for Power -> Failure. Joypad changes from 2.4Ghz connection to wired connection on PC.

Conclusion: It works while playing. It does not change to wired connection when using power plug or powerbank. Except you plug it in an USB Host.