= GUI =
* Qt?
= Audio in/out & speaker driver =
* Reuse existing driver?
** Already connected to main harness, easier to hack in low-power audio signals rather than the high-power
* Figure out source muxing
** Aux
** BT
** AM/FM
** MP3
= BT audio & control =
* Get EVM and get proof-of-concept working
= Display, backlight, buttons, LEDs =
* Find existing display that fits, or try to find pin out of existing display?
= CAN interface =
* ??
= Operating System(s) =
* Can I get away with just PI + uCs? Can I afford and/or integrate an FPGA?
** KRM-1Z10-512 and has Zynq-7000: 100 PL IO, 38 MIO
** PI has acceleration and display driving already in the bag
** FPGA can simplify rest of system interface
** Perhaps PI + one of those super-cheap CPLD/FPGA things from secret project