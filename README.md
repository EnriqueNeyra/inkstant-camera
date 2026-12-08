# Inkstant: The Instant Camera That Never Runs Out of Film

<!-- Renders of the case, standing in until there are photos of a finished camera. -->
<p align="center"><img src="docs/images/hero-pair.jpg" width="100%" alt="Inkstant from the front and from the back, with a photo on its e-paper print"></p>
<p align="center">
  <img src="docs/images/hero-front.jpg" width="32%" alt="The front: the lens and the vents">
  &nbsp;
  <img src="docs/images/hero-back.jpg" width="32%" alt="The back: the e-paper print showing a photo">
  &nbsp;
  <img src="docs/images/hero-print-off.jpg" width="32%" alt="The print pulled off the back of the camera">
</p>
<p align="center"><sub>Renders of the 3D-printed case.</sub></p>

### A Raspberry Pi instant camera. Each photo develops on a small colour e-paper print that pops off for you to keep, and is saved at full size for your phone. No app, account or internet needed.

> **Building one?** The 3D-printable case and a step-by-step PDF guide to the whole build are in the **[Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans)**. The software, and everything on this page, is free.

**[How it works](#how-it-works) · [What you need](#what-you-need) · [Build it](#build-it) · [Install the software](#install-the-software) · [Using Inkstant](#using-inkstant) · [Troubleshooting](#troubleshooting) · [For developers](#for-developers)**

---

## How it works

- **Shoot:** tap the shutter button. The photo develops on the print in about 15 seconds.
- **Keep:** pull the print off. E-paper keeps its picture without power. Put a fresh print on and keep shooting.
- **Share:** hold the shutter button and the print shows a QR code. Scan it to see every photo in your phone's browser.
- **Slideshow:** while the camera is off, it wakes every hour to show another photo.

No soldering and no wiring: the boards plug into each other, and the camera connects with a ribbon cable.

---

## What you need

<!-- Photo of all the parts laid out goes here. -->

| Part | What to get | Notes |
|---|---|---|
| **Raspberry Pi** | [Raspberry Pi 3B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/) | Or a 3A+, 4B or Zero 2 W ([compare them](#which-raspberry-pi)) |
| **Camera** | [Arducam 12MP IMX708 autofocus](https://www.amazon.com/dp/B0C9PYCV9S) | The 75° lens |
| **Camera cable** | 15-pin to 15-pin, 150 mm | The camera's box may only have a 15-to-22-pin one, which fits a Zero 2 W or Pi 5, not the others ([Raspberry Pi's](https://www.raspberrypi.com/products/camera-cable/)) |
| **Battery** | [PiSugar 3 Plus](https://docs.pisugar.com/docs/product-wiki/battery/pisugar3/pisugar-3-series) | 5000 mAh. Its two buttons are the shutter and power |
| **Prints** | [Waveshare 3.6" e-Paper HAT+ (E)](https://www.amazon.com/dp/B0G656R3M9) | One per print. Get the **HAT+ (E)**, not the bare screen |
| **microSD card** | 32 GB or larger, A1-rated | |
| **Case** | 3D-printed, from the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans) | Bambu 3MF, STEP and STL files, with a PDF guide to printing and assembling it |
| **Magnets** (optional) | Disc magnets, 6 mm across and 2 mm thick | 8 for each print, to stick it on the fridge |

You'll also need a small screwdriver, a USB-C charger, and a computer on the same Wi-Fi.

### Which Raspberry Pi?

The **3B+** is the main board and the easiest to buy. The 3A+, 4B and Zero 2 W run the same software and fit the same case.

<details>
<summary><b>Compare the boards</b></summary>

<br>

| Board | Camera cable | Good to know |
|---|---|---|
| **Pi 3B+** | 15-to-15 pin | Recommended |
| **Pi 3A+** | 15-to-15 pin | Light on the battery, but often sold out |
| **Pi 4B** | 15-to-15 pin | Focuses fastest, and uses the most battery |
| **Pi Zero 2 W** | 15-to-22 pin | Buy it **with headers**. 2.4 GHz Wi-Fi only, and its light doesn't show through the case |

The Pi 3B and Pi 5 also run the software. [HARDWARE.md](HARDWARE.md#other-boards) has the measurements for every board.

</details>

---

## Build it

This page covers the electronics and the software. For printing and assembling the case, with a picture of every step, see the guide in the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans).

Work with everything switched off, and touch something metal before handling the camera board: static can damage it.

> [!WARNING]
> Put a print on **straight, with each of the Pi's 40 pins in its own hole**. One pin or one row out connects 5 V to the wrong pins and can damage the Pi.

### 1. Charge the PiSugar

Charge it over USB-C, then switch it off: if its four lights are on, hold **PWR** until they go out.

### 2. Mount the Pi on the PiSugar

Peel the film off the PiSugar's screw posts. Set the Pi on top, with the PiSugar's spring pins under the Pi's 40-pin header, and fit all four screws.

**Zero 2 W:** only the two posts beside the header line up. Fit those two screws. Nothing goes under the other two holes.

### 3. Connect the camera

Lift the flap on the Pi's camera connector (labelled **CAMERA**; on a Zero 2 W it's on the short edge). Push the cable in straight, **metal contacts facing away from the flap**, and press the flap down. Do the same at the camera board.

### 4. Put a print on

Line the print's socket up over the Pi's header, with no pin left over at either end, and press straight down. To take it off, pull straight up without rocking it.

### 5. Close the case

Print and assemble the case from the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans), following its PDF guide. To design your own instead, [HARDWARE.md](HARDWARE.md#what-the-case-has-to-do) has what a case needs.

---

## Install the software

About half an hour, mostly waiting.

### 1. Prepare the SD card

In [Raspberry Pi Imager](https://www.raspberrypi.com/software/), choose these, then write the card:

| Setting | Choose |
|---|---|
| Device | Your Pi. **Raspberry Pi 3** covers the 3B+ and 3A+ |
| Operating system | Raspberry Pi OS (other) → **Raspberry Pi OS Lite (64-bit)** |
| Hostname | `inkstant` |
| Username and password | Your choice |
| Wi-Fi | Your home Wi-Fi and your country |
| SSH | On, with password login |

### 2. Turn it on and connect

Put the card in the Pi. Press **PWR** briefly, then press and hold it until the PiSugar's lights count up. After two minutes, connect from Terminal (Mac or Linux) or PowerShell (Windows):

```bash
ssh your-username@inkstant.local
```

Type `yes` if it asks, then your password (it doesn't show as you type).

### 3. Run setup

```bash
curl -fsSL https://raw.githubusercontent.com/EnriqueNeyra/inkstant-camera/main/setup.sh | sudo bash
```

It takes 15 to 25 minutes, then restarts the camera. If something goes wrong, it says what to fix, and running it again is safe.

### 4. Take your first photo

1. Wait for the light to stop blinking and stay on.
2. **Tap BTN.** The light winks, and the photo develops on the print.
3. **Hold BTN**, then scan the QR code on the print with your phone.
4. In the gallery, open **Settings → Advanced → Setup check**. Every row should have a tick, or a hint to fix it.

---

## Using Inkstant

### Buttons

Both are on the edge of the PiSugar.

| Button | Do this | What happens |
|---|---|---|
| **BTN** (shutter) | Tap | Take a photo |
| | Hold for 2 seconds | Start or stop sharing |
| | Double-tap while sharing | Switch between your home Wi-Fi and the camera's own |
| **PWR** | Press, then press and hold | Turn on |
| | Hold while on | Turn off |

- **Hold still for a second after the light winks.** The wink means the tap was read, and the photo is taken just after it.
- BTN takes no photos while a photo develops or while sharing.

### The light

| Light | Meaning |
|---|---|
| **On** | Ready: tap BTN to take a photo |
| **Slow blink** | Wait: starting, developing, sharing or turning off |
| **Quick wink** | Your photo is being taken |
| **Off** | The camera is off |

No wink after a tap means no photo. Start sharing, and the gallery says why at the top.

### Prints

- **No print on?** Photos are still saved. The newest one develops on the next print you put on.
- **Pulled a print off while it developed?** That photo develops on the next print instead.
- **Any photo can go on the print:** open it in the gallery and tap **Show on camera**.

<details>
<summary><b>Looking after prints</b></summary>

<br>

From Waveshare's advice for the display:

- Keep prints out of long direct sunlight, which can damage the screen for good.
- Use them between 0 and 40 °C. Cold can tint the colours.
- A picture left on for months can burn in. Before storing a print, make it white: turn the slideshow off, then turn the camera off with the print on. Store prints for at most 6 months.

</details>

### Getting your photos

<p align="center"><img src="docs/images/print-share-screen.png" width="400" alt="The print showing a QR code for the gallery"></p>

**Hold BTN** and the print shows a QR code. Scan it with your phone's camera to open the gallery in your browser.

<p align="center">
  <img src="docs/images/gallery-photos.png" width="30%" alt="The gallery: every photo, by day">
  &nbsp;
  <img src="docs/images/gallery-print.png" width="30%" alt="A photo seen as the print shows it">
  &nbsp;
  <img src="docs/images/gallery-settings.png" width="30%" alt="The gallery's settings">
</p>

- **Save a photo:** open it, press and hold it, then choose "Save to Photos" (iPhone) or "Download image" (Android).
- **Save or delete many:** tap **Select**, pick photos or whole days, then **Download** (one ZIP) or **Delete**.
- **See the print:** switch from **Photo** to **Print**.
- **Settings:** the sliders icon at the top right.

**At home,** the camera shares over your Wi-Fi. **Away,** it makes its own, and the print shows two QR codes: the first joins the camera's Wi-Fi, the second opens the gallery. If your phone says there's no internet, stay connected.

No QR code? Go to **`inkstant.local`** (or the address on the print) on your Wi-Fi, or **`10.42.0.1`** on the camera's.

**To stop sharing,** hold BTN again. On battery, it stops by itself after 10 minutes without use.

> [!NOTE]
> The gallery has no login. While sharing, anyone on the same Wi-Fi can open it, delete photos, change settings and see the camera's Wi-Fi password.

### Battery, sleep and the slideshow

| | |
|---|---|
| **Sleep** | After 5 minutes without photos. The light stays on, and the next photo takes a second longer |
| **Turning off** | After 10 minutes without use |
| **Battery saver** | On by itself at 20%: sleeps after 1 minute, and turns off and stops sharing after 5 |
| **Low battery** | A warning at 15%, and the camera turns off at 5% |
| **Charging** | Plug USB-C into the PiSugar; its four lights show the charge. It doesn't turn the camera on. The charging chip gets hot (50 to 80 °C), so leave air around it |
| **Slideshow** | While off, the camera wakes every hour to show another photo. When it can't (slideshow off, low battery, clock not set, or no photos), the print turns white as the camera turns off. **Take the print off first** to keep its photo |
| **Clock** | The battery keeps the time. If it runs flat, share at home, or tap **Use this phone's time** in Settings |

All of these can be changed in the gallery's **Settings**, along with Wi-Fi, the date and time, and updates. **Advanced** has Flip camera and Flip display (for a camera built differently), developer mode, the setup check and logs.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| `Could not resolve hostname inkstant.local` | Wait a minute and try again, and check the hostname you set in Imager. Or use the Pi's address from your router's app: `ssh your-username@192.168.1.23` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Normal after re-flashing the card. Run `ssh-keygen -R inkstant.local`, then connect again |
| Setup stops: "couldn't reach GitHub" or "No internet" | Check the Pi joined your Wi-Fi (the name and password in Imager), wait a minute, and run it again |
| Setup stops: "No PiSugar on I2C" | Turn off, check the Pi sits flat on the spring pins, turn on, and run it again |
| Setup stops: "PiSugar firmware … is too old" | It needs firmware 1.2.4 or newer. Ask PiSugar support for an update |
| Setup warns: "No camera found" | Turn off and reseat the cable at both ends, metal contacts facing away from the flaps. Check it's the right cable for your Pi |
| Can't SSH in after setup | Normal: the camera turns Wi-Fi off to save battery. SSH works while sharing at home, or turn on Settings → Advanced → Developer mode |
| A monitor shows nothing | Normal: setup turns HDMI off to save power. Use SSH |
| The light doesn't show through the case | The opening isn't lined up with the Pi's green light (a Zero 2 W's doesn't show). Before setup, the light only flickers now and then |
| The print never changes | If **Show on camera** says there's no display module, the print isn't all the way on. Pull it off and press it on again, straight |
| The gallery won't open | Check your phone is on the same Wi-Fi as the camera, or on the camera's own. Guest networks can block this: double-tap BTN to switch to the camera's Wi-Fi |
| "Can't be reached" in Chrome on iPhone | Open it in Safari, or turn off Chrome's "Always use secure connections" |
| `inkstant.local` doesn't open on Android | Use the number address on the print |

**More help:** **Settings → Advanced → Setup check** names most problems and how to fix them. Over SSH, `sudo inkstant-ctl selftest` runs the same check, and `sudo journalctl -u inkstant` shows the camera's log.

---

## For developers

[SPEC.md](SPEC.md) is the full design record: how the software behaves, every decision, and the sources behind them. [HARDWARE.md](HARDWARE.md) has every part's measurements, for designing a case.

<details>
<summary><b>Commands over SSH</b></summary>

<br>

These work once the software is installed, in developer mode or while sharing at home.

| Command | What it does |
|---|---|
| `sudo inkstant-ctl status` | Battery, camera, print, sharing and storage |
| `sudo inkstant-ctl selftest` | Run the setup check |
| `sudo inkstant-ctl share on` | Start sharing and print the gallery's address (`--hotspot` for the camera's own Wi-Fi) |
| `sudo inkstant-ctl share off` | Stop sharing |
| `sudo inkstant-ctl dev on` / `off` | Developer mode on or off |
| `sudo inkstant-ctl shutdown` | Turn off cleanly (`--reboot` to restart) |
| `sudo inkstant-ctl rollback` | Go back to the previous version |
| `sudo journalctl -u inkstant -f` | Watch the camera's log live (Ctrl+C to stop) |

`share off`, `share on --hotspot` and `dev off` can turn the Wi-Fi off or move it, which ends your SSH session.

- **Repair:** run the setup command again. It keeps your photos and settings.
- **Change a setup option later:** `sudo /opt/inkstant/current/install/install.sh --reconfigure` with the options below. `--ref` only works with the setup command, and `--no-home` doesn't forget a saved network: use Settings for that
- **Uninstall** (keeps your photos; add `--purge` to delete them): `sudo /opt/inkstant/current/install/uninstall.sh`
- **The installer's log:** `/var/log/inkstant-install.log`

</details>

<details>
<summary><b>Setup options</b></summary>

<br>

Setup asks nothing; these change its defaults. Add them after `bash -s --`, for example `... | sudo bash -s -- --dev`. The gallery's Settings can change developer mode and both Wi-Fi networks later.

| Option | What it does |
|---|---|
| `--dev` | Developer mode: home Wi-Fi and SSH stay on |
| `--no-reboot` | Finish without restarting |
| `--check` | Run the checks and change nothing |
| `--ref <branch or tag>` | Install that branch or tag instead of the latest release |
| `--hotspot-ssid NAME`, `--hotspot-password PW` | The camera's Wi-Fi name and password (default `Inkstant-XXXX` and a random password) |
| `--home-ssid NAME`, `--home-password PW`, `--no-home` | The home network for sharing (default: the Wi-Fi set up in Imager) |
| `--country CC` | The Wi-Fi country, if Imager didn't set it (default `US`) |
| `--camera-port cam0\|cam1` | Pi 5 only: which camera connector (default `cam1`) |
| `--force-model` | Try anyway on a board that isn't supported |

From a copy of this repository on the Pi, `sudo ./setup.sh` installs that copy.

</details>

<details>
<summary><b>How the software is organised</b></summary>

<br>

- **Camera app** (`src/inkstant/camera_app`): runs as `inkstant.service`. It owns the camera (Picamera2), the display, the light, sleep and the battery saver, the slideshow and sharing.
- **Imaging** (`src/inkstant/imaging`): turning a photo into a print (dithering to the display's six colours), and the share screen.
- **Gallery** (`src/inkstant/gallery`): a small Flask app served by Waitress on port 80 as the unprivileged user `inkstant-web`. It only runs while sharing, and asks the camera app to make every change over a Unix socket.
- **Hardware layer** (`src/inkstant/hw`): GPIO, the e-paper driver, the camera, the PiSugar and Wi-Fi (NetworkManager), each with a fake for the tests and the simulator.
- **Installer** (`setup.sh`, `install/`): `setup.sh` downloads the latest release and runs `install/install.sh`, which installs the packages and pisugar-server. `install/configure.py` writes every file, and is safe to run again.
- **Tools** (`tools/`): a desktop simulator, bench tests for the real hardware, the palette tuner and the release builder.

On the Pi, the code runs from `/opt/inkstant/current` with Raspberry Pi OS's own Python packages. Photos and settings live in `/var/lib/inkstant`.

</details>

<details>
<summary><b>Tests and the simulator</b></summary>

<br>

With [uv](https://docs.astral.sh/uv/) and Python 3.13:

```bash
uv venv --python 3.13 .venv && uv pip install --python .venv -r requirements-dev.txt
```
```bash
.venv/bin/python -m pytest
```
```bash
.venv/bin/python tools/sim.py --port 8080
```

The simulator runs the real camera app on fake hardware, with the gallery at `http://localhost:8080` and the print's picture in `sim/display.png`. Type a key and Enter: `b` taps BTN, `h` holds it, `d` double-taps it, `p` presses PWR, `w` starts a slideshow wake, `m` puts a print on or takes it off, `c` plugs the charger in or out, `l 15` sets the battery to 15%, and `q` quits. `--no-module` starts with no print on.

</details>

<details>
<summary><b>Bench tests on the real hardware</b></summary>

<br>

`tools/bench/` has one script per hardware test. Stop the camera app before a Python script, and start it again afterwards:

```bash
sudo systemctl stop inkstant
sudo python3 /opt/inkstant/current/tools/bench/camera_fullres.py
sudo systemctl start inkstant
```

The shell scripts run with `sudo sh` instead, and manage the app themselves; each one's header says how.

| Script | Checks |
|---|---|
| `camera_fullres.py` | Full-resolution capture, camera memory, JPEG and print times, sleep and wake |
| `shutter_latency.py` | Shutter delay at several frame rates, tapping BTN (`--auto` without tapping) |
| `settle.py` | Focus, exposure and colour settling |
| `epd_show.py` | The display: test chart, step timings, no print, pulling it off mid-update |
| `inputs.py` | Print detect and BUSY; `--light` steps through every light pattern |
| `pisugar_probe.py` | PiSugar socket, settings, firmware, clock, alarm, BTN taps, watchdog |
| `poweroff_test.sh`, `wake_cycle.sh`, `boot_timing.sh` | The power cut after shutdown, the slideshow wake, boot-to-ready time |
| `share_e2e.md` | A checklist for sharing with an iPhone and an Android phone |

Results are saved in `/var/lib/inkstant/bench`. `tools/palette_tuner.py` tunes the print colours on the real panel.

</details>

<details>
<summary><b>Publishing a release</b></summary>

<br>

Bump `VERSION`, then push a tag `v<VERSION>` (for example `v1.0.1`). CI runs the tests, builds `inkstant.tar.gz` and `SHA256SUMS` with `tools/build_release.py`, and attaches them to a GitHub release. The setup command installs the latest release, and cameras find it under Settings → Software → Check for updates.

</details>

### Project status

The software is complete, tested against simulated hardware, and supported on the Pi 3B+, 3A+, 4B and Zero 2 W. Still to try: battery life, the PWR button, charging, swapping prints while the camera is on, and the light through the case. The case files are in the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans).

---

## Credits and license

- The e-paper driver (`src/inkstant/hw/epd.py`) follows Waveshare's [epd3in6e driver](https://github.com/waveshareteam/e-Paper), and keeps their permission notice.
- The battery board runs PiSugar's [pisugar-server](https://github.com/PiSugar/pisugar-power-manager-rs), which the setup script downloads from PiSugar's releases.
- Inspired by other e-paper cameras: Strange Inventions' [*I Invented Digital Film*](https://www.youtube.com/watch?v=9giyTIqTx1w), Cameron Dowd's [ESP32 e-paper Polaroid](https://liliputing.com/this-diy-e-paper-instant-camera-is-like-a-digital-polaroid-for-ephemeral-photos/), and befinitiv's [*Digital Film Cartridge for Analog Cameras*](https://www.youtube.com/watch?v=5DdQN0NVVT0).

Inkstant is free to build, use, change and share for **noncommercial** purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE): for yourself, as a gift, or with a school or club. Selling cameras, kits or the software needs permission; ask in a GitHub issue. Because it limits commercial use, it's "source-available" rather than open source.

The case files in the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans) are sold separately and aren't part of this repository. They're for personal, noncommercial use: please don't re-upload or share them.
