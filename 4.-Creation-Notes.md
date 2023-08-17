# Optional BIOS

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/9478da2a-012a-4495-af47-01589cada728" width=400>

The original BIOS chip is an AMTEL AT27LV512A. It has a stick on top that says "270809-001B". The BIOS version shipped with my card was from Jun 5th, 1997.

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/14126cf1-fada-44dc-8072-62689ed19471" width=400>

I dumped the BIOS by creating a pin-shifted version of the PLCC-32 to DIP adapter, since the AT27LV512A has a strangely shifted pinout from modern flash chips.

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/91324ade-27c6-4eac-b07b-9bcc82b052fa" width=600>

I then attempted to re-program the BIOS chip without noticing that this chip is one-time-programmable. The result was some of the bit were pulled low permanently and the BIOS corrupted. This forced me to look for a replacement. However, due the age of this chip, it's not widely available and price was unreasonably high.

I investigated and noticed that it's possible to use more modern flash type chips such as the Microchip SST39VF010. These modern ones are available everywhere and very cheap, and they are re-programmable.

I investigated the pinout of the BIOS chip and found out that all the needed lines except CE# & OE# are already on the add-on board. So there's no reason to not attempt it.

<img src="https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/eb9f1111-0edf-42e8-aef8-2bfb294467ec" width=500>

Luckily for the CE# & OE# lines, there are two NC pins on the bottom connector, in very convenient locations for soldering jumper wires to.