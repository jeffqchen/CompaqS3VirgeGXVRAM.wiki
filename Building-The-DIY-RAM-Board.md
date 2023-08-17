The DIY RAM board is simple - it contains 2MB of SGRAM, as well as an optinal PLCC-32 socket for modern flash/EEPROM BIOS chip.

# Parts
- PCB (4-layer, 1.6mm) - [Gerber File](https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/blob/main/KiCAD/gerbers/Compaq%20S3%20Virge%20GX%20VRAM%20Addon%20Board.zip)

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/e5838e84-2a3f-42c5-9570-433966f164b6" width=600>

*Final PCB is slightly different from this photo thanks to various improvements*


## Connectors
- Top pin Header: 20x4 Pin Header, Female, 2mm pitched. Plastic part has a height of 6.34mm
- Bottom pin header: 20x4 Pin Header, Male, 2mm pitched.

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/b2648bc6-42f4-47e1-a514-b2aa411e2f05" width=400><img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/a10f6a3c-cba8-44ef-88cc-e076555b7950" width=400>

I bought mine from [AliExpress](https://www.aliexpress.com/item/1005005662024816.html). These are 4x30 so I had to trim them to 4x20. For the female connector, pluck out the pins on the 21th column with a pair of pliers and cut the plastic on that column with a sharp blade or side cutter.

## Socket (Optional)
- PLCC-32 socket, through hole version, post pitch 2.54mm - [Link](https://www.digikey.ca/en/products/detail/54020-32030LF/4292083)

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/37c46d2e-f34d-4054-8bd2-39f3cd7da78f" width=400>


## Chips & Components
- [2x] 128K x 32bit x 2 Banks 100MHz SGRAM.
  - I chose the KM4132G271BQ-10. There are other choices such as the MB81G83222-010.
- [16x] 0.1uF, 6.3V SMD ceramic capacitor. Imperial 0603 size.


# Prepare The Parts

For the male pin header, you need to make sure the pin 46 on row 3, column 6 is snipped on the mating side. Otherwise the connector won't be able to go in. You can go in with a pair of side cutter, or use a syringe need to rock it back and forth and fatigue it.

For the PLCC-32 socket, check the bottom of the socket. if there is any support sticking out that makes the socket body sit taller, cut it flush with a side cutter, since the socket has a good chance of interfering too much with some SMD components on the vide card itself.

# Building

Pay attention to the silkscreen and solder components on the correct side of the PCB.

All connectors and socket are on the [Inside] of the board.

You can start by soldering on the RAM chips and the SMD capacitors around them. These RAM chips are drag-solder friendly, so it wouldn't hurt to take this as a chance to practice.

Inserting the pin header connectors into the connectors on the video card. Then lay the PCB onto the pins. Solder the corners of the pin headers while pressing down on it to make sure the PCB is snug. Then proceed to solder all the rest of the pins. Due to the fine pitch of the pin header, it's possible to make bridges. Make sure you double check the work before testing.

*Do NOT attempt to remove the board from the video card without soldering a lot of the pins, as you might end up pulling the few soldered pins out of the female connector. It'll be a hassle to reseat the pulled pins back in.*

## Optional BIOS Socket

Remove the add-on board with the soldered pin header connectors, flip it over and seat the PLCC-32 socket into the [Inside] in the correct orientation. Install the add-on board again with the socket in place, press it down and make sure the board is as level as possible, then solder in the PLCC socket.

### Connect CE# & OE# On The Card

![bios_jumpers](https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/d347a9d4-51fd-4bb3-977b-4f64da0050ea)

Solder two wires to the bottom pin header and two points on the video card as shown above. The add-on board also has a helper indicator just in case.

#### Disable Original BIOS

You must remove or disable the original BIOS chip before you can use your own.

I suggest cutting the OE# line to the original chip on the video card and solder a jumper wire from the OE# pin to the Vcc pin on the original chip itself to make sure it doesn't output anything.

![QQ20230817-131937](https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/424f36bb-54ee-4647-b8a3-4896fba1bcf2)
