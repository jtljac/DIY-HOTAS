My take on a custom HOTAS. Currently only WIP Joystick so far.

This project aims to take components from other custom joysticks to build one suited to me. It should be noted that I
have not used a commercial HOTAS setup before, I just don't want to pay for that, so this project may include some naive
decisions.

## Features
### Joystick
- 3 Hall Effect Axis (XY + Twist Z-Axis)
- Replaceable Joystick Body
- 28 button inputs
  - 2 Face 5 way hats
  - 1 Index 5 way hat
  - 1 Thumb 5 Way hat
  - 2 Face buttons
  - 1 Pinky button
  - Dual stage primary trigger
  - Forward and backward secondary trigger
  - 1 Mini Joystick click
- Face Mini Joystick
- Hall Effect Axis Brake lever


## Features (In Detail)
### Replacable Joystick
The joystick connects to the gimble using a 4 pin GX16 connector. The joystick has a separate microcontroller that
talks to the gimble's microcontroller, on startup explaining how many buttons and axis are available, then sending 
updates when it's inputs change.  
This, whilst slightly complex, allows seemlessly changing the joystick out to new joysticks with completely different 
buttons or axis inputs.

## BOM


### Joystick
| Part                           | Source                                                                                                                                      | Note                                                                                                      |
|:-------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------|
|  | | |

### PCBs

| Part                           | Source                                                                                                                                      | Note                                                                                                      |
|:-------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------|
| NRF52840 ProMicro or n!icenano | [AliExpress](https://www.aliexpress.com/item/1005006446457448.html)<br/> [niceKeyboards](https://nicekeyboards.com/nice-nano/#find-a-store) |[Please read it before buying red ProMicros](https://github.com/gargomoma/fakeTec_pcb/issues/30)           |
| HT-RA62                        | [Heltec](https://heltec.org/project/ht-ra62/)<br/> [AliExpress](https://www.aliexpress.com/item/1005005543917617.html)                      | I'd get it directly from heltec                                                                           |
| XB8089D0 BMS                   | [LCSC](https://www.lcsc.com/product-detail/C2760005.html)                                                                                   |                                                                                                           |
| 3x AO3400A MOSFETs             | [LCSC](https://www.lcsc.com/product-detail/C347475.html)<br/> [AliExpress](https://www.aliexpress.com/item/1005007115799728)                | Quite frankly, any logic level N-Channel MOSFET with a `SOT-23` footprint that takes at least 5v will do. |
| SMD JST PH2.0mm Socket         | [LCSC](https://www.lcsc.com/product-detail/C295747.html)<br/> [LCSC](https://www.lcsc.com/product-detail/C7429689.html)                     |                                                                                                           |
| SMD 805 Resistors              |                                                                                                                                             | You'll need 1x 1k, 3x 10K, 1x 680K, 1x 1M                                                                 |
| SMD 805 Ceramic Capacitors     |                                                                                                                                             | You'll need 2 x 100nF                                                                                     |
| 2x smd Button                  | [LCSC](https://www.lcsc.com/product-detail/C41427500.html)                                                                                  | You want something around 4 x 3 x 2                                                                       |
| OLED SSD1306 i2c (optional)    | [AliExpress](https://www.aliexpress.com/item/1005005970901119.html)                                                                         |                                                                                                           |
| Battery connection (optional)  | [AliExpress](https://www.aliexpress.com/item/1005002564191148.html)                                                                         | This is an example.                                                                                       |
| Glue Stick Sprint Antenna      | [AliExpress](https://www.aliexpress.com/item/1005008671071222.html)                                                                         |                                                                                                           |
| Antenna (Recommended           | [AliExpress](https://www.aliexpress.com/item/1005004607615001.html)                                                                         |                                                                                                           |
| Antenna pigtail (recommended)  | [AliExpress](https://www.aliexpress.com/item/4001287491018.html)                                                                            | It may underperformed with a cheap black pigtail.                                                         |
| PCB                            |                                                                                                                                             | Use your favourite company to get the PCB. I use [JLCPCB](https://jlcpcb.com/)                            |

## Base Projects
This project remixes several other HOTAS Projects.

## [Olukelo's Gimble](https://www.thingiverse.com/thing:2496028)
The gimble for this Joystick is a mostly plain [Olukelo's Gimble](https://www.thingiverse.com/thing:2496028), bar the 
gimble lever arm, which is changed for [MagniBY's Twist Rudder Controls](https://www.thingiverse.com/thing:4762654)

## [MagniBY's Twist Rudder Controls](https://www.thingiverse.com/thing:4762654)
I've added a twist Z-Axis to the joystick using [MagniBY's Twist Rudder Controls](https://www.thingiverse.com/thing:4762654).
This project uses [my remix](https://www.thingiverse.com/thing:7273117) for slightly easier printing, plus a further
modification to extend the joystick adapter for added stability.

## [Bajer21's DIY HOTAS](https://github.com/Banjer21/DIY-HOTAS) - [Reddit 1](https://www.reddit.com/r/HotasDIY/comments/1imxi3q/diy_hotas_project/), [Reddit 2](https://www.reddit.com/r/HotasDIY/comments/1j80b3v/3d_files_for_diy_hotas/)
The joystick is mainly [Bajer21's DIY HOTAS](https://github.com/Banjer21/DIY-HOTAS). This has numerous changes listed
below:

### Changes
#### Joystick Body
- Removed Z Axis (Replaced with [MagniBY's Twist Rudder Controls](https://www.thingiverse.com/thing:4762654))
- Changed Mounting to use [JFlyer81's F-16 Sidestick Grip](https://www.thingiverse.com/thing:4544115)'s Mounting System
- Changed joystick and base connection to use [MagniBY's Soleil](https://www.thingiverse.com/thing:5976575) GX16 
  circular connector design
- Replaced the Left and Right Body screws with M3 scres and M3 Heat inserts

#### Brake Lever
- Removed pocket in the middle to make printing easier
- Added extra peg for alternative spring
- Changed pocket on side of axle bit and added another one on the other side for torsion springs
- resized magnet hole for a 5x5x5mm cube magnet with .1mm tolerance

#### Primary Trigger
- Changed button pushing peg for a grub screw

#### PCBs
- Completely remade all PCBs
  - Face buttons
  - Secondary Trigger
  - LEDs
  - Primary Trigger (Not previously provided)
  - Thumb Hat (Not previously provided)
  - Index Hat (Not previously provided)
  - Pinky Button (Not previously provided)
