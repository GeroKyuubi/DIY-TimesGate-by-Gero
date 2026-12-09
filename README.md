
[![Store](https://img.shields.io/badge/Tindie-Store-green.svg)](https://www.tindie.com/stores/gero87/)

# DIY-TimesGate-by-Gero
Bring your desk to life with TimesGate, a compact, fully customizable 4-screen desktop dashboard powered by the ESP32-S3. Whether you want to monitor crypto prices, track forex rates, check live weather, view custom retro pixel art, or keep an eye on world clocks and countdowns, TimesGate puts real-time information right at your fingertips.

A compact, customizable information dashboard powered by ESP32-S3 and four ST7789 color displays.

TimesGate is a DIY smart desktop dashboard designed around an ESP32-S3 and four independent 1.69" 240×280 ST7789 TFT displays.

# Hardware Features & Pinout

Microcontroller: ESP32-S3 DevKit

Displays: 4x ST7789 Color LCD Screens (240x280) connected via an optimized SPI bus.

Physical Buttons:

- BOOT Button (GPIO 0): Used to enter Configuration / Captive Portal mode.
- RESET Button (EN to GND): Performs a physical hardware restart of the board.
- Widget Cycle Button (GPIO 15): Instantly cycles through available widgets on Display 1 (Screen #0) without rebooting.

# First-Time Setup & Wi-Fi Configuration
When you power on TimesGate for the first time—or if no Wi-Fi credentials are saved—it automatically boots into Captive Portal / AP Mode.
1.	Power up the device using a USB-C cable.
2.	Open the Wi-Fi settings on your phone, tablet, or PC and connect to the network named:
👉 TimesGate-DIY
3.	Once connected, a configuration page should open automatically. If it doesn't, open a web browser and go to:
👉 [http://192.168.4.1](http://192.168.4.1)
4.	Fill in your details on the setup page:
- Wi-Fi SSID & Password: Your home/office network credentials.
- Weather Setup: Type your city name (e.g., London, New York, Rome).
- Custom Note: Write a personal text message or memo.
- Countdown Setup: Set an event title and target date/time.
- Custom Pixel Art Editor: Use the interactive 16x16 grid to draw your own retro icon.
- Display Configuration: Assign your preferred widget to each of the 4 screens.
5.	Click SAVE & CONNECT. The device will save your preferences, restart, and connect to your Wi-Fi network.

# Operating the Device
- Normal Operation: Once connected to Wi-Fi, TimesGate synchronizes time via NTP and begins fetching live data for your active widgets.
- Changing Display 1 Widget on the Fly: Press the physical button connected to GPIO 16 to cycle forward through all available widget types on the first screen dynamically.
- Reconfiguring / Changing Wi-Fi: If you need to change your settings or Wi-Fi network later, press and hold the BOOT button (GPIO 0) while the device is running to re-enter the Captive Portal mode.

# Available Widgets
- World Clock: Displays 4 major timezones side-by-side (UTC, CET, EST, CST).
- Demo Counter: A simple incrementing loop counter.
- Matrix Digital Rain: Cyberpunk-style falling green and white characters.
- Open-Meteo Weather: Live vector weather icons, temperature, and relative humidity.
- Forex Rates: Real-time exchange pairs (EUR/USD, EUR/GBP, EUR/CNY, USD/CNY).
- Crypto Tracker: Live prices for Bitcoin (BTC/USD) and Ethereum (ETH/USD).
- Pixel Art Heart & Anime: Retro pre-loaded pixel graphics.
- Notes Widget: Displays multi-line custom notes entered via the WebUI.
- Countdown Widget: Live ticking countdown timer for your special events.
- Custom Pixel Art: Displays your custom drawings made via the WebUI 16x16 editor.
- PhotoFrame: Use a microSD card to display JPEG/JPG photographs on the TFT display, including slideshow implementation with automatic image changes every 60 seconds.
- Wellness Clock: Set your city once and get a live local clock — plus gentle on-screen reminders to drink water (every hour), rest your eyes (every 30 min), and stretch (every 90 min), each with its own blinking icon so you can't miss it.

<img width="1280" height="961" alt="1" src="https://github.com/user-attachments/assets/72189f02-9d45-4b5c-92a6-4a659d6654b5" />

<img width="1280" height="961" alt="2 5" src="https://github.com/user-attachments/assets/9d1c54ee-4672-47ad-9680-4cc54d6bd6d3" />

<img width="961" height="1280" alt="20" src="https://github.com/user-attachments/assets/e595f9e0-b4e5-4ce9-abb7-b50ebfc450fa" />


# Special thanks to PCBway
<img width="190" height="60" alt="PCBwayLogo" src="https://github.com/user-attachments/assets/36e288e9-a43e-4c37-b82c-c58afb56bfa1" />


The PCBs for this product are sponsored and produced by PCBWay. As always, their service was amazing and the facbrication as well as the shipping was fast. Because of the all-in-one customs and shipping price the handling of taxes and other fees was very easy.

You can make your own PCB at:

https://pcbway.com/g/4Aojj9

<img width="1280" height="961" alt="3 PCB latoA" src="https://github.com/user-attachments/assets/d359ec69-8568-4bef-81cf-a2e34a44f909" />

<img width="906" height="905" alt="18" src="https://github.com/user-attachments/assets/18a87413-5c91-4a3a-9b31-2643181bf935" />

<img width="882" height="416" alt="image" src="https://github.com/user-attachments/assets/cda30638-01e3-4fb3-86df-1994f95a27f4" />

<img width="1280" height="961" alt="photo_2026-12-06_08-58-37 (2)" src="https://github.com/user-attachments/assets/dc9f5874-b439-4b1a-96a4-c36160c21b8f" />


# YouTube
https://youtu.be/GzR63EFKAmk

https://youtu.be/NMMNuCBsxi4

https://www.youtube.com/watch?v=tZPYGTmLObg

# STL
https://makerworld.com/en/models/3343331-esp32-s3-and-tft-1-69-st7789#profileId-3798803

https://makerworld.com/en/models/3434748-diy-timesgate#profileId-3916315

https://makerworld.com/en/models/3772648-stand-for-pcb



# Still Work In Progress... stay tuned!!!



