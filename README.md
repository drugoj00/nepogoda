[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/

<img src="icon.png" alt="" width="96" align="right">

# My Nepogoda

**Weather, clock widgets and live wallpapers for Android phones, Android TV and TV boxes. No ads.**

![My Nepogoda](banner.png)

⭐ If the app is useful, please star this repository: it costs nothing and helps others find it.

## Download

**Version 14.0.** [MyNepogoda-14.0.apk](https://github.com/drugoj00/nepogoda/releases/latest) (Assets) · [Releases](https://github.com/drugoj00/nepogoda/releases)

SHA-256: `06b8918eba88221413a77e1d1edbca1b59b187e1f5b58c01bcbfe36640b2a3fc`

## Features

- Forecast: now, by hours and by days (each day opens into night, morning, day and evening)
- “Picture by hour”: scroll the forecast hours with a finger or the TV remote and the whole picture moves to that time (sky, sun, moon and stars, clouds, rain and snow, clock, date, readings); below are sunrise, sunset, the moon and the list of all days
- “Panel background” setting for “Picture by hour”: the dark background under the text is off by default and can be brought back with a slider up to 100%
- 19 weather sources and an Auto mode: 9 work without a key, 10 need your own key
- Place by GPS and network: while the city field is empty the forecast follows you (the “Location” permission is asked once; without it the place is detected by IP address)
- “My places” tab: favorite places with your own names, switched from the forecast in one tap
- Forecast text size 100, 115, 130 or 150 % (buttons and the interface do not change)
- Widgets in 10 sizes and 10 looks; forecast by days, by hours or every 3 hours; the clock, the city name and the divider line can be hidden
- 54 fonts for the clock and the text, your own TTF or OTF file, 6 weather icon sets, colors and backgrounds
- Your own app on a tap on the clock, the weather or the date
- Live wallpapers with sun, moon phases, stars, clouds, rain, snow, storm, fog and frost; every effect has its own settings
- Wallpapers from the internet: picture of the day or random (Wikimedia Commons, NASA, Openverse; Pexels and Unsplash with your key)
- Weather in the notification bar with the temperature on the icon
- Update interval from 15 minutes to 12 hours or manual
- Update from the app: it checks for a new version once a day (can be turned off)
- Settings to a file and back
- Your own background from photos or from a file; the phone wallpaper (Android 12 and below)
- The wallpaper picture moves when swiping home screens: you set how far and how smoothly
- “Custom color” wallpaper mode; limit for the weather animation time (after it the picture freezes or the effects are removed) and a “Battery use” setting
- Camera instead of the background photo and a 3D tilt of the background on the live wallpaper: both are off by default; these items are not shown on a TV or TV box
- Works with touch and with a TV remote (the keyboard opens only on OK); dark and light theme, 5 main colors

## Screenshots

<img src="screenshots/p1_widget.png" width="215" alt=""> <img src="screenshots/p2_forecast.png" width="215" alt=""> <img src="screenshots/p3_days.png" width="215" alt=""> <img src="screenshots/p4_wallpaper.png" width="215" alt=""> <img src="screenshots/p5_internet.png" width="215" alt=""> <img src="screenshots/p6_widget_setup.png" width="215" alt=""> <img src="screenshots/p7_fonts.png" width="215" alt=""> <img src="screenshots/p8_widget_options.png" width="215" alt=""> <img src="screenshots/p9_file_update.png" width="215" alt="">

<img src="screenshots/t1_forecast.png" width="430" alt=""> <img src="screenshots/t2_day.png" width="430" alt=""> <img src="screenshots/t3_rain.png" width="430" alt="">

## Requirements

Android 6.0 or newer. In version 5.0 “Picture by hour” and the “Panel background” setting were checked on an Android 17 emulator and with a remote on an Android 7.1 TV emulator (the last fix of the current hour was not re-checked on TV). The camera background was checked on an Android 17 emulator and, in a preliminary build, on a Samsung phone with Android 15 (the camera picture itself and the tilt movement were not checked there by eye). The released file was not checked on a real phone or TV box. Android 6 was not checked. Widgets on TV were not tested.

Built-in photos: Wikimedia Commons, CC0 and public domain. Fonts: SIL Open Font License and Apache 2.0.

## What is sent to the internet

Weather and wallpapers come from the services listed above. They receive the place you ask about and your IP address. If no city is set, the place is detected by GPS and network when the “Location” permission is given (the coordinates go to the weather service and, to get the place name, to OpenStreetMap Nominatim or BigDataCloud), otherwise by IP address (ipwho.is, ipapi.co or geojs.io). The “Location” permission is optional: it is asked once at the first start and by the button in settings. Once a day the app asks GitHub whether a new version is out (this can be turned off). Camera permission: it is needed only for the “Camera instead of the background” item, which is off by default; the permission is asked when you turn it on, and camera frames are not saved or sent anywhere.

## News and help

- Telegram: [t.me/PhoneInWindowSound](https://t.me/PhoneInWindowSound)

## Support the project

The app is free. If you find it useful, you can support development with a bank card, Google Pay or USDT. For USDT use the TRON (TRC20) network only: coins sent over another network are lost.

- Card or Google Pay (from 50 UAH): https://secure.wayforpay.com/button/bba92579a4647
- USDT (TRON TRC20): `TXk32CLkwJryTqhmkw6urcM5CacJgPsSpJ`
