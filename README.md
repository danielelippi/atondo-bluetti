# atondo One

**English** · [Italiano](README.it.md)

Your **Bluetti** power stations on your home computer, **over Bluetooth, without the Bluetti
cloud**. When the Bluetti servers are down you still see the charge, solar input and outputs,
and you can switch AC and DC on and off. From your phone too, when it's on your home Wi-Fi.

It's a free program, a spin-off of [atondo](https://atondo.app), made after dinner to help out:
it's not an official product and has nothing to do with Bluetti. No data leaves your computer.
It comes **without warranty**: use it at your own risk.

## What you need

- A PC with **Windows 10 or 11** and **Bluetooth** (almost every laptop and mini PC has it;
  otherwise a USB Bluetooth dongle works).
- The PC **close to the power station**: a few meters, like the phone app.
- **The Bluetti app closed** on your phone: the power station accepts one Bluetooth connection
  at a time.

## How to use it

1. In the right column, under **Releases**, open the latest version and download
   **atondo-one.exe**.
2. Double-click it.
   - Windows shows **"Windows protected your PC"**: the program has no paid digital
     signature. Click **More info** and then **Run anyway**.
   - Windows asks whether to allow network access: choose **Private networks** and allow,
     if you also want to see it from your phone.
3. The browser opens the **panel** (`http://localhost:8091`) and the atondo icon appears next
   to the clock (green if everything answers, orange if something doesn't).
4. In the panel press the antenna's **⚙** and start the **Bluetooth** search: nearby Bluettis
   appear; pair the ones that are yours.

**The dashboard** (tiles to tap, handy on a tablet) is at `http://localhost:8090`.

**From your phone**: with the phone on the home Wi-Fi open `http://PC-NAME:8091` (panel) or
`:8090` (dashboard).

**Icon next to the clock**: click to open the panel; right-click for **Open dashboard**,
**Open log**, **Start with Windows** (starts by itself at sign-in, without opening the page)
and **Quit** (to stop it).

**To see it away from home** without opening ports on the router: install
[Tailscale](https://tailscale.com/download) (free) on the PC and on the phone and sign in with
the same account. Then, from anywhere, open `http://PC-NAME:8091` on your phone with Tailscale
active. The program stays closed to the internet: only your devices reach it.

**To update it** download the new version and replace the file.

## Models

Those recognized by the [bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib) library
(AC2A, AC50B, AC60, AC70, AC180, AC200, AC300, AC500, EB3A, EL10, Elite 30 and 100 V2, EP500,
EP600, EP760, EP800, PR30 and PR100 V2…), the AP300 and the S1 plug.

On a power station's card, the small corner at the bottom right opens **all the values** it
sends over Bluetooth.

If no Bluetti appears: it is off, far away or connected to something else (the phone app, or
another program), or the computer's Bluetooth is off.

If you have a Bluetti the program doesn't recognize, or the values look wrong: in the panel open
the antenna's **⚙**, then **Log**, press **Copy** and paste the text in your message: it is
needed to add it.

## Licenses

atondo One is free. The exe contains these libraries, each under its own license:
[bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib) (MIT, © Patrick762),
[bleak](https://github.com/hbldh/bleak) (MIT),
[bleak-retry-connector](https://github.com/Bluetooth-Devices/bleak-retry-connector) (MIT),
[cryptography](https://github.com/pyca/cryptography) (Apache 2.0 / BSD),
[pyasn1](https://github.com/pyasn1/pyasn1) (BSD), [crcmod](https://pypi.org/project/crcmod/) (MIT),
[simpleeval](https://github.com/danthedeckie/simpleeval) (MIT), Python (PSF) and
[PyInstaller](https://pyinstaller.org) (GPL with an exception for built programs).
