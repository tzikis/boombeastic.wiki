## About
This is a special version of the well-known [Boombeastic Project](https://github.com/resin-io-projects/boombeastic), Resin.io’s Raspberry Pi-based, smart connected speaker.

What’s special about this is that the Boombeastic Transducer doesn’t have a speaker! Instead, it uses a special device, called a transducer, that vibrates whatever surface it’s on top of.

To put simply, speakers vibrate their conical-shaped front side, which causes sound (vibrations in the air). A transducer vibrates a whole surface (a table, a desk, a window, a chair, even your own skull if you put it on your head!) making that surface into a speaker.

And it looks like this:
![](https://www.dropbox.com/s/q6lcwrt3y9aq4so/IMG_4760.JPG?raw=1)

Intrigued? Take a look at [this video](https://youtu.be/XXOpyM1k5eI)!

Of course, a Friday Hack wouldn’t be anything without some 3D printed parts and a custom PCB to replace a couple of cables, so we did that too! They are definitely not necessary, but how else would we geek out?

made by [tzikis](http://tzikis.com)

## Bill of Materials

|  Name |  Manufacturer/Publisher | Link  |  Qty |
|---|---|---|---|
|  3D Printed Parts |  Resin.io | [Bottom](https://drive.google.com/file/d/1wAB8Zpb6cCIDXVYbMhm-yioCPyes8Xte/view?usp=sharing)/[Top](https://drive.google.com/file/d/1i9TDuELSwUDeSF545yyZmE8WEwsC3M4-/view?usp=sharing)  | 1  |
|  Adafruit MAX98357 I2S Class-D Mono Amp | Adafruit  |  [Adafruit](https://www.adafruit.com/product/3006)/[Pimoroni](https://shop.pimoroni.com/products/adafruit-i2s-3w-class-d-amplifier-breakout-max98357a) |  1 |
| Raspberry Pi Zero W  |  Raspberry Foundation |  [Adafruit](https://www.adafruit.com/product/3400)/[Pimoroni](https://shop.pimoroni.com/products/raspberry-pi-zero-w) |  1 |
| Micro SD card (at least 4GB and class 10), we recommend the [SanDisk Ultra](https://www.sandisk.com/home/memory-cards/microsd-cards/ultra-microsd) | Amazon  | [co.uk](https://www.amazon.co.uk/SanDisk-Ultra-MicroSDHC-Memory-Adapter/dp/B00M55C0VU)/[com](https://www.amazon.com/SanDisk-Class-Micro-Adapter-SDSDQUA-008G-A11A/dp/B0085EG6OW/)/[it](https://www.amazon.it/SanDisk-Imaging-Memoria-MicroSDHC-Adattatore/dp/B00MBTKT6S)  |  1 |
|  Raspberry Pi Universal Power Supply (Black 2.5A Power Supply) |  Raspberry Foundation/Adafruit |  [Pimoroni](https://shop.pimoroni.com/products/raspberry-pi-universal-power-supply)/[Adafruit](https://www.adafruit.com/products/1995) |  1 |
| Large Surface Transducer with Wires - 4 Ohm 5 Watt  | Adafruit  |  [Adafruit](https://www.adafruit.com/product/1784) |  1 |
| Custom Raspberry Pi Hat  | Resin.io  | [EAGLE Files](https://drive.google.com/file/d/12Nhdq-Zi5WZAemOP3llDaZqoVMs4j4p_/view?usp=sharing)  | 1  |

## Assembly

Step 1. Solder ALL THE THINGS

![](https://www.dropbox.com/s/juqddfp30gr42nc/IMG_4758.JPG?raw=1)
This will be the end result, albeit with a better looking, factory-made PCB

Start by soldering the Adafruit MAX98357 I2S Class-D Mono Amp. Make sure it’s facing like the picture above. First, solder the 2-pin Screw Terminal, then solder the male headers on the top side of the board. Then solder the terminals to the Custom Raspberry Pi Hat. Finally, solder the Custom Raspberry Pi Hat to the Rapsberry Pi Zero W

Step 2. Add your SD card. We’re assuming you’ve already programmed it with Resin.io. If not, follow [this guide](https://github.com/resin-io-projects/boombeastic/wiki/Provisioning) for Provisioning your device with the necessary software.

Step 3. Connect the Transducer
Pass the Transducer’s cable through the small hole in the 3D Printed Bottom Part, then connect the ends to the Screw Terminals. You should have something like this:

![](https://www.dropbox.com/s/2x6tmhyjv3oxkqf/IMG_4741.JPG?raw=1)
![](https://www.dropbox.com/s/hrevauhzeb3gchp/IMG_4742.JPG?raw=1)

Note that we’ve added some double-sided tape to the Transducer’s top side, so that we can stick the Bottom 3D Printed part to it and it will stay stable. We’ve also done the same to stick the Transducer to the table, and we definitely recommend this if you’re going to keep it stationary, because it seems to improve sound quite a bit.

Step 4. Put Everything Together
Stick the Raspberry Pi Zero onto the Bottom 3D Printed Part, in the special holding notch. Then, plug the Top 3D Printed Part onto the Bottom 3D Printed Part, making sure that the orientation is such that the window of the Top 3D Printed Part is in the same side as the micro-USB connector of the Raspberry Pi Zero W, so that you can plug in the cable. 

Step 4. You’re done! Plug in the cable and power it up!

If you have more questions about the software, configuration, etc, visit the [original project's wiki](https://github.com/resin-io-projects/boombeastic/wiki)