# Requirements
## Display
* Original is 6.5"
 - Can PI foundation's 7" fit? (can I trim theirs)? Possibly find alternate 6.5" or 7" with resistive touch
* Boot to Qt supports RPI
## Audio
* Must support last configured audio source within seconds of power on
* All audio functionality (including buttons) independent of display
* https://www.amazon.com/dp/B004S50ZDA/?coliid=I22W6CQ0D5FRIL&colid=36WMYZC8MTQNR&psc=1&ref_=lv_ov_lig_dp_it
* 2x https://www.amazon.com/dp/B000LP4RMG/?coliid=IBB4Y1DHQ4VWQ&colid=36WMYZC8MTQNR&psc=0&ref_=lv_ov_lig_dp_it
* Sources:
** AUX: Analog
** BT: I2S
** MP3: Analog? I2S? M3 or RPI?
** RADIO: Analog
* Could use I2S 4ch 2:1 MUX to select between BT/RPI/M3
* M3 might be able to take I2S in and output again?
## CAN-bus
* mcp2515?
## Radio
* https://www.sparkfun.com/products/12938 ? Si4703
** Neat, supports digital info too!
## BT
* AVRCP or BT HID for control?
* http://processors.wiki.ti.com/index.php/CC256x
* May require MSP43x for easier integration (stack software)
## GPS?
## Power

# Processors
* RPI
** Display
** Fall-back plan for MP3 playback
** SD vs SD+USB vs USB boot speeds
* M3
** Master system control (power, enabled, etc)
** Buttons
** CAN-bus
** Volume & source (codec control)
** MP3 playback
** Storage: Plain-old-SD/MMC card
** GPS?
* MSP43x
** BT stack & control