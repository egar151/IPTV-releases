# IPTV Appliance for Raspberry Pi

**English** · [Español](README.es.md)

Turn a Raspberry Pi into a small IPTV box for your TV: it powers on and returns to the last channel by itself, you control it with the TV remote or from your phone, and it updates itself with signed packages.

This repository holds the **image to install it** and the **updates**. The current app version is **1.0.18**.

The device's own screens and menus are in Spanish. This guide gives each label as it appears, with its meaning.

## What it does

- **Live TV:** your M3U channels with a program guide, favorites, and an on-screen guide you drive with the TV remote.
- **Your phone as the remote:** open `http://iptv.local` in the browser, nothing to install.
- **Pause, rewind and record:** to the microSD card or to a USB drive.
- **Movies and series:** with covers, genres, descriptions, search and "Continue watching", if your provider gives you those playlists.
- **Streaming platforms:** with a free TMDB key, it marks which titles in your list are on Netflix, Prime Video, Disney+, HBO Max and others.
- **Watch on the phone:** any channel or title, in the phone's browser.
- **Project:** photos, looping videos, signs with a QR code, and slideshows on the TV.
- **Whiteboard:** draw on the TV from a phone or tablet, over a plain color, a sports court or a photo.
- **Games:** *Stop* (the categories word game), each player on their own phone, joining with a QR code.
- **Turns the TV on and off** over HDMI-CEC.

## Installing it for the first time

No programming, keyboard or mouse needed: you flash a microSD card, plug the Pi into the TV, and finish the setup from your phone.

The device **does not include channels**. You need the playlist address (M3U) from your IPTV provider.

Total time: about 20 minutes, most of it waiting for the card to be written.

### What you need

| Item | Details |
| --- | --- |
| Raspberry Pi | **Pi 5** (tested) or **Pi 4** (compatible, not tested yet). The Pi 3 cannot play HEVC channels |
| Power supply | The official one for your model: **27 W USB-C** for the Pi 5, 15 W USB-C for the Pi 4. With a phone charger the Pi 5 does not boot or stays on "No signal" |
| microSD card | **32 GB or more**, class A1 or better. If you plan to record programs, 64 GB or more |
| HDMI cable | micro-HDMI to HDMI. Plug it into the Pi's **HDMI 0** port, the one next to the power connector |
| Heatsink | Recommended for the Pi 5 (the official Active Cooler) |
| A computer | Mac, Windows or Linux, with a microSD reader. Only for flashing the card |
| A phone | For the setup and as the remote |
| Your channel list | Your provider's M3U address and, if you have it, the guide address (EPG/XMLTV) |

Internet can be Wi-Fi or a network cable. A cable is more stable.

### 1. Download the image

1. Download the image file: **[iptv-appliance-1.0.7.img.xz](https://github.com/egar151/IPTV-releases/releases/download/imagen-1.0.7/iptv-appliance-1.0.7.img.xz)** (600 MB).
2. Do not decompress it: it is flashed as is.

Optional, to check the download is complete: its sha256 hash must be

```
db937937205d6da3c9c4aaf42160776b3c56b866d2102b614b401a8c2945ec68
```

On Mac or Linux, compute it with `shasum -a 256 iptv-appliance-1.0.7.img.xz`; on Windows, with `certutil -hashfile iptv-appliance-1.0.7.img.xz SHA256`.

### 2. Flash the microSD card

The screenshots are from Raspberry Pi Imager 2.0.

1. Install **Raspberry Pi Imager** from <https://www.raspberrypi.com/software/>.
2. Insert the microSD card into the computer and open Raspberry Pi Imager.
3. **Device:** choose your Raspberry Pi model and click **Next**.

   ![Choosing the Raspberry Pi model](img/imager-1-dispositivo.jpg)

4. **OS:** scroll to the **end of the list** and choose **Use custom**.

   ![Use custom, at the end of the OS list](img/imager-2-usar-personalizado.jpg)

5. A file picker opens: select the `.img.xz` you downloaded. "Use custom" stays selected and below it says **Local - 3.1 GB**. Click **Next**.

   ![The image selected](img/imager-3-imagen-elegida.jpg)

6. **Storage:** choose your microSD card and click **Next**. Make sure it is the right one: everything on it is erased.
7. **Customisation:** if it offers to set a user, Wi-Fi or SSH, **leave everything empty** (or answer **No**). The device sets itself up from the phone, and those settings can keep it from booting properly.
8. **Writing:** confirm and wait for it to finish **writing and verifying** (5 to 10 minutes).
9. When it says **Done**, remove the microSD card.

### 3. Connect and power on

1. Insert the microSD card into the Pi.
2. Connect the HDMI cable to the Pi's **HDMI 0** port and to your TV. If you use a network cable, connect it too.
3. Turn on the TV and switch it to that HDMI input.
4. Connect power to the Pi. It has no power button: it boots by itself.
5. **Wait 2 minutes.** The first time, the device prepares the card and reboots once; the screen may go black for a moment. Do not unplug it.
6. The TV shows **Bienvenido** (Welcome) with two QR codes.

### 4. Set it up from your phone

1. With the phone's camera, scan the **first QR code**. The phone joins the **IPTV-Setup-XXXX** Wi-Fi network (the password is also shown on the TV).
2. The phone opens the setup page by itself, like hotel Wi-Fi. If it does not appear, scan the **second code** or open `http://10.42.0.1` in the browser.
3. Choose **your Wi-Fi network** and type its password. With a network cable this step does not appear.
4. Paste the **address of your channel list (M3U)**. If you have the guide address (EPG), paste it too. If your list is a file, you can upload it.
5. Create a **PIN** of 6 to 8 digits and write it down. The settings page asks for it; if you forget it, you have to reset the device.
6. Tap **Conectar** (Connect) and watch the TV: it will say **Conectado** (Connected) and show a new QR code.
7. Put your phone back on your **home Wi-Fi**. Scan that code or open `http://iptv.local`. If it does not open, use the numeric address (IP) shown on the TV.

Channels start showing within a few seconds. The program guide can take a couple of minutes to fill in.

> If the Wi-Fi password was wrong, the phone goes back to the IPTV-Setup network by itself and the page says so. Fix it and tap Conectar again.

### 5. Update to the latest version

The image ships with app version 1.0.7. Most of the features listed above arrive with the update, so do it before you start using the device:

1. On the phone, open `http://iptv.local` and tap **Ajustes** (Settings). Enter your PIN.
2. Scroll to **Actualizaciones** (Updates) and tap **Buscar actualización** (Check for updates).
3. If it says **Hay una versión nueva** (A new version is available), tap **Instalar** (Install) and confirm. It takes about a minute and the video cuts out for a few seconds.

Your channels, favorites and settings are kept when you update.

## How to use it

- **Phone** (`http://iptv.local`): tap a channel to watch it on the TV. It has search, favorites, the guide, movies, recordings and a remote with arrows. The newer remote, designed for one hand, opens by tapping **v2** at the top or at `http://iptv.local/v2`: there, Project, Whiteboard and Games are under the **Más** (More) tab. You can add it to your phone's home screen as if it were an app.
- **TV remote** (if your TV has HDMI-CEC: SimpLink on LG, Anynet+ on Samsung, Bravia Sync on Sony):
  - **Up / down arrows:** change channel. The **number keys** tune directly.
  - **OK:** pause and resume. **Left / right:** go back and forward 10 seconds.
  - **Back:** open the guide on the TV. The address of the phone remote is shown there too.
  - **0:** home screen, with shortcuts to live TV, channels, the guide, movies and search.
- **Turning it off:** turn off the TV as usual. The device stops playing by itself and stays on, ready for next time. There is no need to unplug it.

## If something goes wrong

| What happens | What to do |
| --- | --- |
| The TV says **"No signal"** and the Pi only shows a red light | The power supply is not strong enough. Use the official one for your model |
| "No signal" with the green light blinking | Check that the cable is in **HDMI 0** and the TV is on the right input. Wait the 2 minutes of the first boot |
| The **Bienvenido** screen does not appear | Flash the microSD card again, answering **No** to the customization settings |
| The phone does not open the page after joining IPTV-Setup | Open `http://10.42.0.1` in the browser. Turn off mobile data for a moment if the phone insists on using it |
| `http://iptv.local` does not open | Use the IP shown on the TV (**Info** or **Back** button on the remote). Check that the phone is on the same Wi-Fi as the device |
| **"No se pudo cargar la lista"** (The list could not be loaded) | The M3U address is wrong or has expired. Fix it in Ajustes |
| **"Reconectando…"** (Reconnecting) | The channel dropped; it retries by itself. If it happens on every channel, check your internet |
| A warning about your provider's **maximum connections** | Your plan allows few connections at a time. Adjust the number in Ajustes → Grabaciones (Recordings) and avoid using the same plan on another device |
| There is picture but **no sound** | Use the Pi's **HDMI 0** port |
| The TV remote does nothing | Enable HDMI-CEC in the TV's settings. On LG the CH+ / CH− keys do not reach the device: use the arrows |
| You changed your router or Wi-Fi | After 2 minutes without a network, the TV shows **Bienvenido** again: repeat step 4 |

## Starting over

- **From the phone:** Ajustes → Zona de peligro (Danger zone) → **Restablecer de fábrica** (Factory reset). It erases the list, the favorites, the PIN and the Wi-Fi, and goes back to the Bienvenido screen.
- **If you forgot the PIN:** flash the microSD card again (steps 2 to 4).

## Privacy and security

- Your playlist address and your PIN are stored only on your device.
- The device does not accept connections from the internet: it is controlled only from your own network.
- Updates are signed; the device rejects any package that does not carry the right signature.

## About this repository

- The image to flash is in the [`imagen-1.0.7`](https://github.com/egar151/IPTV-releases/releases/tag/imagen-1.0.7) release.
- AirPlay (mirroring the screen of an iPhone, iPad or Mac) needs image 1.0.14 or newer, which is not published here yet; it does not arrive with an update.
- The other releases (`v1.0.x`) are the update packages that devices download by themselves: `iptv-app-<version>.tar.gz`, `manifest.json` and its signature `manifest.json.sig`. There is no need to download them by hand.
- This repository contains no source code.
