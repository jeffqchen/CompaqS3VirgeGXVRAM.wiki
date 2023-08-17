# Intro

The Compaq S3 Virge GX uses the S3 Virge GX 86C385 chipset. This chipset does not have any datasheet available, but its earlier sibling, the S3 Virge 86C375, has its full datasheet available online.

The Virge supports up to 4MB of EDO RAM, instead of the SGRAM used on this Virge GX card. Therefore the actual signals were different and this had me confused for some time.

# Signals & Pinout

The Virge GX, exactly like the Virge, uses a 10-bit address bus and a 64bit-wide data bus. Two 128K x 32-bit x 2 banks SGRAM chips were used to consist one half of the supported memory space.

The Virge uses RAS0 and RAS1 lines to select different halves of the supported VRAM space (0-2MB v.s. 2-4MB). However with the GX, this was changed. The GX uses pin 177 and 196 for the respective memory spaces and connect to the CS# line on the actual ram chips. Pin 177 and 196 were both marked N/C on the datasheet of the Virge, so you might be able to imagine the mystery and confusion.

The pin headers is a mirror of the signals going to the onboard RAM banks, except for the CS signal. I still had to painstakingly map it out in order to be able to move forward.

During the mapping process, I noticed the BIOS chip also sits on the data bus, with the extra CE# and OE# pins to control its behavior.

# Pinout

Pin number goes from top to bottom, left to right.

## Top Connector

![pin_top](https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/aa7285ff-5af7-4738-b8df-5984558c60a1)

| Pin | Definition |
|-----|------------|
| 1   | PD44-DQ12  |
| 2   | GND        |
| 3   | PD34-DQ02  |
| 4   | PD33-DQ01  |
| 5   | GND        |
| 6   | PD32-DQ00  |
| 7   | PD47-DQ15  |
| 8   | GND        |
| 9   | PD49-DQ17  |
| 10  | PD50-DQ18  |
| 11  | GND        |
| 12  | PD53-DQ21  |
| 13  | OE0-CAS    |
| 14  | GND        |
| 15  | PD07-DQ07  |
| 16  | PD06-DQ06  |
| 17  | GND        |
| 18  | PD03-DQ03  |
| 19  | PD01-DQ01  |
| 20  | GND        |
| 21  | GND        |
| 22  | PD35-DQ03  |
| 23  | GND        |
| 24  | PD45-DQ13  |
| 25  | PD46-DQ14  |
| 26  | NC-MECH    |
| 27  | GND        |
| 28  | PD48-DQ16  |
| 29  | GND        |
| 30  | PD51-DQ19  |
| 31  | PD52-DQ20  |
| 32  | PD54-DQ22  |
| 33  | GND        |
| 34  | 8K3V3-HCKE |
| 35  | GND        |
| 36  | PD05-DQ05  |
| 37  | PD04-DQ04  |
| 38  | PD02-DQ02  |
| 39  | GND        |
| 40  | PD00-DQ00  |
| 41  | PD43-DQ11  |
| 42  | PD36-DQ04  |
| 43  | PD37-DQ05  |
| 44  | GND        |
| 45  | PD40-DQ08  |
| 46  | GND        |
| 47  | PD63-DQ31  |
| 48  | PD61-DQ29  |
| 49  | PD60-DQ28  |
| 50  | GND        |
| 51  | PD57-DQ25  |
| 52  | GND        |
| 53  | PD55-DQ23  |
| 54  | NC         |
| 55  | PD15-DQ15  |
| 56  | GND        |
| 57  | PD12-DQ12  |
| 58  | GND        |
| 59  | PD10-DQ10  |
| 60  | PD08-DQ08  |
| 61  | PD42-DQ10  |
| 62  | GND        |
| 63  | PD41-DQ09  |
| 64  | PD38-DQ06  |
| 65  | GND        |
| 66  | PD39-DQ07  |
| 67  | PD62-DQ30  |
| 68  | GND        |
| 69  | PD59-DQ27  |
| 70  | PD58-DQ26  |
| 71  | GND        |
| 72  | PD56-DQ24  |
| 73  | WE         |
| 74  | GND        |
| 75  | PD14-DQ14  |
| 76  | PD13-DQ13  |
| 77  | GND        |
| 78  | PD11-DQ11  |
| 79  | PD09-DQ09  |
| 80  | GND        |

## Bottom Connector

In order to connect the optional BIOS, I used pin 39 and 80, which were NC, as the CE# and OE# signals.

![pin_bottom](https://github.com/jeffqchen/CompaqS3VirgeGXVRAM/assets/25773768/513d9912-f3c8-45fb-99cb-842dcf61735b)

| Pin | Definition    |
|-----|---------------|
| 1   | GND           |
| 2   | CAS4-HDQM0    |
| 3   | CAS2-LDQM2    |
| 4   | GND           |
| 5   | 179-DSF       |
| 6   | 181-BA        |
| 7   | GND           |
| 8   | MA8-A8        |
| 9   | MA5-A5        |
| 10  | GND           |
| 11  | MA2-A2        |
| 12  | PD24-DQ24     |
| 13  | GND           |
| 14  | PD26-DQ26     |
| 15  | 3V3-L         |
| 16  | GND           |
| 17  | PD30-DQ30     |
| 18  | PD31-DQ31     |
| 19  | GND           |
| 20  | 3V3-L         |
| 21  | CAS7-HDQM3    |
| 22  | GND           |
| 23  | 3V3-H         |
| 24  | 3V3-H         |
| 25  | CAS0-LDQM0    |
| 26  | GND           |
| 27  | 196-CS        |
| 28  | GND           |
| 29  | MA7-A7        |
| 30  | MA3-A3        |
| 31  | 3V3-H         |
| 32  | GND           |
| 33  | PD25-DQ25     |
| 34  | GND           |
| 35  | PD27-DQ27     |
| 36  | PD28-DQ28     |
| 37  | PD29-DQ29     |
| 38  | GND           |
| 39  | NC (BIOS CE#) |
| 40  | GND           |
| 41  | CAS6-HDQM2    |
| 42  | CAS3-LDQM3    |
| 43  | GND           |
| 44  | RAS0-HCLK     |
| 45  | GND           |
| 46  | NC_MECH       |
| 47  | OE1-RAS       |
| 48  | MA6-A6        |
| 49  | GND           |
| 50  | MA1-A1        |
| 51  | GND           |
| 52  | PD23-DQ23     |
| 53  | PD22-DQ22     |
| 54  | PD20-DQ20     |
| 55  | GND           |
| 56  | PD19-DQ19     |
| 57  | GND           |
| 58  | PD16-DQ16     |
| 59  | 3V3-L         |
| 60  | 8K3V3-LCKE    |
| 61  | GND           |
| 62  | CAS5-HDQM1    |
| 63  | CAS1-LDQM1    |
| 64  | GND           |
| 65  | 3V3-H         |
| 66  | RAS0-LCLK     |
| 67  | GND           |
| 68  | 3V3-H         |
| 69  | MA4-A4        |
| 70  | GND           |
| 71  | MA0-A0        |
| 72  | 3V3-L         |
| 73  | GND           |
| 74  | PD21-DQ21     |
| 75  | 3V3-L         |
| 76  | GND           |
| 77  | PD18-DQ18     |
| 78  | PD17-DQ17     |
| 79  | GND           |
| 80  | NC (BIOS OE#) |