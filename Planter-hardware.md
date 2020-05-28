# Base OS and hardware

Dirty Harry Planter is designed to be run on [any recent Debian/Raspbian/Ubuntu version](Planter-OS-support).

It was tested with the following hardware:

- Raspberry Pi 3B/3B+ (Raspbian Jessie/Stretch/Buster)
- Raspberry Pi 4B version 4GB (Raspbian Buster or Ubuntu 20.04 LTS)
- Raspberry Pi Zero (Raspbian Jessie/Stretch, no support for OpenCV-based modules, limited functionality)
- Asus TinkerBoard (TinkerOS based on Debian Stretch)
- [NanoPi NEO2](https://botland.com.pl/pl/moduly-nanopi/8582-nanopi-neo2-allwinner-h5-quad-core-1ghz-512mb-ram.html?search_query=neo2&results=2) (customized Ubuntu 16.04 LTS, no support for OpenCV-based modules)

It can however be run on **any other hardware, including any ordinary laptop or desktop computer**, running standard version of Debian or Ubuntu.

# Display devices

Dirty Harry Planter can be run "blindly" (without any display attached, which is not recommended in most scenarios, but possible), or it can use any GPIO-based display device.

Right now, it has drivers for 3 display devices:

- [Pimoroni Blinkt!](https://shop.pimoroni.com/products/blinkt) - recommended choice, works with all Raspberry Pi models, very power-efficient
![Pimoroni Blinkt!](https://cdn.shopify.com/s/files/1/0174/1800/products/Blinkt_67c0ebde-d0ab-474f-be1a-3a05b1e35489_256x256.JPG)
- [Waveshare RGB LED Hat](https://botland.com.pl/pl/raspberry-pi-hat-klawiatury-i-wyswietlacze/8869-rgb-led-hat-nakladka-do-raspberry-pi-4b3b3bzero-waveshare-12725.html) - this option allows displaying more detailed data about internal operations, especially when working with multi-partition USB drives, unfortunately works stable only with Raspberry Pi 3B+ model
- [NanoHat OLED](http://wiki.friendlyarm.com/wiki/index.php/NanoHat_OLED) - text display for NanoPi-series devices (not compatible with Raspberry Pi or other hardware), 8 lines of text + 3 customizable buttons, comes with [fancy aluminum enclosure](https://botland.com.pl/pl/moduly-nanopi/9478-zestaw-complete-starter-kit-z-nanopi-neo2-512mb.html)

Planter core application emits "events" instead of directly communicating with the display, so writing new drivers is very easy. The only limitation is that the device has to use GPIO, not HDMI.

Also, it's easy to customize Planter by changing LED order and colors for particular events (each driver has a file with mapping between logical events and physical display details, that can be edited to fit your preferences).

### Examples

This is the example look of Raspberry Pi 3B/3B+ with Pimoroni Blinkt!, in some random enclosure, with all LEDs enabled into random/demo colors:

![Blinkt example](https://botland.com.pl/39505-large_default/blinkt-8x-led-rgb-adresowane-nakladka-dla-raspberry-pi.jpg)

This is the actual [recommended enclosure](https://botland.com.pl/pl/obudowy-do-raspberry-pi-3b/3863-obudowa-raspberry-pi-model-3b3b2b-simple-przezroczysta-matowa.html) (mat, semi-translucent):

![Enclosure](https://botland.com.pl/71941-large_default/obudowa-raspberry-pi-model-3b3b2b-simple-przezroczysta-matowa.jpg)

# Power source

When run on SBC-class hardware like Raspberry Pi, Planter is powered from USB - either from AC adapter, power bank, or even external computer via normal USB port. However in the field, the most typical scenario is powering it from power bank.

#### There are 2 types of power banks:

- ones with some kind of "protection", that will turn off after a few seconds, when the connected device doesn't respond in any way on USB data line (eg. most PQI power banks, otherwise very good, behave like this)
- ones without such protections - and **only such models (see below) will work properly with Raspberry Pi**

How to distinguish between them? Connect any cheap LED light or any other **passive** device to them, turn on and wait 10 seconds.

### Recommended power banks

- Anker PowerCore Slim 5000

![Anker PowerCore Slim 5000](https://cdn.shopify.com/s/files/1/0262/6954/8641/products/tajori-anker-powercore-slim-5000-mah-black-1739052384285_256x.jpg)

# Which hardware should I choose?

**There is no single optimal version of Planter hardware.** Each type comes with different limitations:

### Platforms with just 512MB RAM

- Raspberry Pi Zero
- NanoPi NEO2

Both these platforms doesn't support anything more than simple data interception and/or planting - no [face detection/recognition](Face), no [Jericho](Jericho) engine etc. Additionally Raspberry Pi Zero comes with no built-in network interface.

On the other hand, NanoPi NEO2 comes with the best enclosure:
- smallest one, elegant
- 8-line text LCD display
- 3 programmable buttons
- stereo jack with microphone support and sound quality good enough to disguise the whole device as music player/streamer

### Raspberry Pi 3B

**The best model for working in the field, doing simple data interception and/or planting opetations:**

- the most common to buy/replace on hardware failure, and one of the cheapest
- the most power efficient and stable when underpowered
- no need for fan, no thermal related problems (like in 4B)
- the biggest choice of enclosures (easier to disguise/hide)
- has 4 USB ports
- powerful enough to handle up to 3-4 simultaneous operations
- powerful enough for [face detection/recognition](Face) on photos
- only 1GB RAM, not enough performance for [faceswap](Celeb) operations

### Raspberry Pi 3B+

In most cases, you should avoid this model:

- performance only a bit better than 3B
- much more power hungry, and less stable when underpowered
- but is the only model really 100% compatible with Waveshare RGB LED Hat

### Raspberry Pi 4B

- 4B model is 6-7x more powerful than 3B, and has 2 or 4 GB RAM, 2 real USB 3.0 ports and Gigabit Ethernet port
- enough performance/RAM for altering photos by [Jericho](Jericho) engine and [faceswap](Celeb) operations on single photos
- very serious power requirements - **problematic to find a good power bank**
- overheating problems, requires external fan (or run it only for very short times, or in winter temperatures)
- attaching display (Blinkt, Waveshare or any other) and fan at the same time requires soldering - and fan may possibly require often replacements after working in the field, in bad conditions (which means frequent soldering)
- overall: 4B is good either for very quick operations, done rarely, or for rather stationary use

### Asus Tinker Board

- **absolutely best performance to heat/power consumption ratio, and doesn't need fan!**
- Tinker Board is advertised as (mostly) compatible with Raspberry Pi - in fact it has a lot of small but annoying differences - getting through them is easy, if you have some IT/admin/devops experience
- [drivers for Pimoroni Blinkt!](https://tinkerboarding.co.uk/forum/thread-565.html)
