# atondo-bluetti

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

1. In the right-hand column, under **Releases**, open the latest version and download
   **atondo-bluetti.exe**.
2. Double-click it.
   - Windows shows **"Windows protected your PC"**: the program has no paid digital signature.
     Click **More info**, then **Run anyway**.
   - Windows asks whether to allow network access: choose **Private networks** and allow it,
     if you want to see it from your phone as well.
3. Your browser opens the page, and the atondo icon shows up next to the clock (green when
   everything answers, orange when something doesn't). Switch on **Pair new Bluetooth devices**:
   the Bluetti units nearby show up with a switch; turn it on for the ones that are yours.

**From your phone**: with the phone on your home Wi-Fi, open the address shown at the bottom
of the page, for example `http://PC-NAME:8765`.

**Icon next to the clock**: click to open the page; right-click for **Start with Windows**
(starts by itself when you sign in, without opening the page), **Open log** and **Quit** (to
stop it).

**To see it away from home** without opening ports on your router: install
[Tailscale](https://tailscale.com/download) (free) on the PC and on your phone and sign in with
the same account. Then, from anywhere, open `http://PC-NAME:8765` on your phone with Tailscale
on. The program stays closed to the internet: only your own devices can reach it.

**To update it** download the new version and replace the file.

## Models

The ones supported by the [bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib) library
(AC2A, AC50B, AC60, AC70, AC180, AC200, AC300, AC500, EB3A, EL10, Elite 30 and 100 V2, EP500,
EP600, EP760, EP800, PR30 and PR100 V2…), the AP300 and the S1 plug.

On each card, **all values** opens the full list of what the power station sends over
Bluetooth (with the original names), for anyone looking for one more figure.

If no Bluetti shows up, look at the top right: **"Bluetooth: N devices around"**. If it's zero,
the computer's Bluetooth isn't working (or is off); if there are many but not your Bluetti, it's
off, too far, or connected to something else (the phone app, or another program).

If your model shows as **"not recognised yet"**, or the values look wrong, click **Copy data
for the developer** (or **copy data** on the card) and paste the text in your message: it's
what I need to add it.

## Licenses

atondo-bluetti is free. The exe contains these libraries, each under its own license:
[bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib) (MIT, © Patrick762),
[bleak](https://github.com/hbldh/bleak) (MIT),
[bleak-retry-connector](https://github.com/Bluetooth-Devices/bleak-retry-connector) (MIT),
[cryptography](https://github.com/pyca/cryptography) (Apache 2.0 / BSD),
[pyasn1](https://github.com/pyasn1/pyasn1) (BSD), [crcmod](https://pypi.org/project/crcmod/) (MIT),
[simpleeval](https://github.com/danthedeckie/simpleeval) (MIT), Python (PSF) and
[PyInstaller](https://pyinstaller.org) (GPL with an exception for built programs).
