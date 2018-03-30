## About
This is yet another special version of the well-known [Boombeastic Project](https://github.com/resin-io-projects/boombeastic), Resin.io’s Raspberry Pi-based, smart connected speaker.

What’s special about this is that the it doesn’t have a speaker*, like the Boombeastic Transducer, and it's also made into a Beast Panel form factor! That means it's designed to be mounted on the Beast as a Speaker Tile of sorts!

*To put simply, speakers vibrate their conical-shaped front side, which causes sound (vibrations in the air). A transducer vibrates a whole surface (a table, a desk, a window, a chair, even your own skull if you put it on your head!) making that surface into a speaker.

![](https://www.dropbox.com/s/20lt9a72g4s3w43/IMG_4775.JPG?raw=1)

made by [tzikis](http://tzikis.com)

## Bill of Materials

|  Name |  Manufacturer/Publisher | Link  |  Qty |
|---|---|---|---|
|  M4x40mm Screws & M4 Nuts (or similar Imperial) |  Hardware Supply Stores | N/A  | 1  |
|  Laser Cut Wood (7 Layers - 305x305mm, 4mm thick) |  Resin.io | [Link](https://drive.google.com/drive/folders/1GoXpvcX9NY8TH5EPBhye8Uix7MqvZ2ZF?usp=sharing)  | 1  |
|  Adafruit I2S 3W Stereo Speaker Bonnet for Raspberry Pi - Mini Kit | Adafruit  |  [Adafruit](https://www.adafruit.com/product/3346) |  1 |
| Raspberry Pi Zero W  |  Raspberry Foundation |  [Adafruit](https://www.adafruit.com/product/3400)/[Pimoroni](https://shop.pimoroni.com/products/raspberry-pi-zero-w) |  1 |
| Micro SD card (at least 4GB and class 10), we recommend the [SanDisk Ultra](https://www.sandisk.com/home/memory-cards/microsd-cards/ultra-microsd) | Amazon  | [co.uk](https://www.amazon.co.uk/SanDisk-Ultra-MicroSDHC-Memory-Adapter/dp/B00M55C0VU)/[com](https://www.amazon.com/SanDisk-Class-Micro-Adapter-SDSDQUA-008G-A11A/dp/B0085EG6OW/)/[it](https://www.amazon.it/SanDisk-Imaging-Memoria-MicroSDHC-Adattatore/dp/B00MBTKT6S)  |  1 |
|  Raspberry Pi Universal Power Supply (Black 2.5A Power Supply) |  Raspberry Foundation/Adafruit |  [Pimoroni](https://shop.pimoroni.com/products/raspberry-pi-universal-power-supply)/[Adafruit](https://www.adafruit.com/products/1995) |  1 |
| Bone Conductor Transducer with Wires - 8 Ohm 1 Watt  | Adafruit  |  [Adafruit](https://www.adafruit.com/product/1674) |  2 |

## Media

We've made a cut-down version of this device as a demo. Here's a [video](https://youtu.be/40LhipI6SZE) and [some](https://www.dropbox.com/s/48s2rao3dd0a6es/IMG_4776.JPG?dl=0) [pictures](https://www.dropbox.com/s/oi2lc8i266pov4c/IMG_4778.JPG?dl=0). For this demo, we're using 4mm MDF wood and Black Allen-head M4 bolts. We do recommend using Plywood or something similar, at least for the front panel, to make the device look even better.

## Assembly

Step 1. Solder ALL THE THINGS

Depending on what kind of form you got the Adafruit Bonnet in, you may need to solder the 2X20-pin header and the Screw terminals to the board

Step 2. Add your SD card. We’re assuming you’ve already programmed it with Resin.io. If not, follow [this guide](https://github.com/resin-io-projects/boombeastic/wiki/Provisioning) for Provisioning your device with the necessary software.

Step 3. Add the Adafruit Bonnet on top of the Raspberry Pi Zero W. Make sure it's a snug fit

Step 4. Connect the Transducers

Screw the Transducers to the screw terminals on the Adafruit Bonnet, making sure the Red cables connect to the + signs of the screw terminals and the Black cables go to the - signs.

Step 5. Put Everything Together

Start with Layer 7, and lay it on a table facing down (the Beast logo should be facing the table). Add the screws with the screw heads being below Layer 7 and the screws protruding upwards.

Then, add Layer 6 & 5, and add the Transducers, making sure their cables go into the grooves of the laser cut acrylics.

Note that we’ve added some double-sided tape to the Transducers top side, so that it will conduct vibrations better to the wood. Depending on the exact thickness of your wood, you may also need to "fill in" with some paper where the Transducers meet the next layer (Layer 4), so that the Transducers are "sandwiched" nice and snuggly. Otherwise, they will vibrate, but they will not make the wood vibrate therefore reducing the output sound a lot.

Next, add Layers 4, 3, and 2. Make sure they are nicely sandwiched, and the Raspberry Pi is snuggly in place.

Finally, connect the power supply to the micro-USB power slot on the Raspberry Pi Zero W, and add Layer 1 to close the assembly. Add the nuts and screw nicely.

Step 6. You’re done! Plug in the cable and power it up!

If you have more questions about the software, configuration, etc, visit the [original project's wiki](https://github.com/resin-io-projects/boombeastic/wiki)