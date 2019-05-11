Delayed enable for LM2956: https://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+16.13108636308289+50+5+43%0Ar+224+160+288+160+0+47000%0As+112+80+176+80+0+0+false%0Av+112+352+112+80+0+0+40+12+0+0+0.5%0Ar+288+352+288+160+0+47000%0A209+176+208+176+352+0+0.0006799999999999999+11.999999999999966+1%0Ac+224+80+224+160+0+0.0000047+9.558548680327942%0Aw+176+80+224+80+0%0AO+288+160+320+160+1%0Ar+176+208+176+80+0+0.1%0Ag+176+352+176+384+0%0Ag+112+352+112+384+0%0Ag+288+352+288+384+0%0AO+288+80+320+80+1%0Aw+288+80+224+80+0%0Ao+7+64+0+4098+10+0.1+0+1%0A38+0+0+1+101+Resistance%0A

Also consider undervoltage lockout in combination. See http://www.ti.com/lit/ds/symlink/lm2596.pdf for both in section 8.3.

Finally, combine with soft-latch transistors/fets to allow radio logic to stay on as long as desired, then switch off.

Cheap testing supply: https://www.amazon.com/gp/product/B01GJ0SC2C/ref=ox_sc_act_title_1?smid=A2NZAVPM3IAH4E&psc=1