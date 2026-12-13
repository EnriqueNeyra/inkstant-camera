# Inkstant: The Instant Camera That Never Runs Out of Film

<!-- Renders of the case, standing in until there are photos of a finished camera. -->
<p align="center"><img src="docs/images/hero-pair.jpg" width="100%" alt="Inkstant from the front and from the back, with a photo on its e-paper display"></p>
<p align="center">
  <img src="docs/images/hero-print-off.jpg" width="32%" alt="The display pulled off the back of the camera">
  &nbsp;
  <img src="docs/images/hero-prints.jpg" width="32%" alt="The camera with three more displays, each showing a different photo">
  &nbsp;
  <img src="docs/images/hero-fridge.jpg" width="32%" alt="Three displays held on a fridge door by magnets, each showing a photo">
</p>
<p align="center"><sub>Renders of the 3D-printed case.</sub></p>

### A Raspberry Pi instant camera. Each photo develops on a small color e-paper display on the back. Pull it off to keep it, like an instant print, or leave it on and the next photo replaces it. Every photo is also saved at full size for your phone. No app, account or internet needed.

<p align="center">
  <b>Building one?</b> The <a href="https://syntropylabs.io/products/inkstant-camera-build-plans"><b>Inkstant Camera Build Plans</b></a> include all the 3D model files for the camera enclosure, and a complete step-by-step PDF build guide, so you can go from parts to your first photo.
</p>
<p align="center">
  <a href="https://syntropylabs.io/products/inkstant-camera-build-plans"><img src="docs/images/get-the-build-plans.svg" height="60" alt="Get the Build Plans"></a>
</p>

**[How it works](#how-it-works) · [What you need](#what-you-need) · [Build it](#build-it) · [Install the software](#install-the-software) · [Using Inkstant](#using-inkstant) · [For developers](#for-developers)**

---

## How it works

- **Shoot:** tap the shutter button. The photo develops on the display in about 15 seconds.
- **Keep it:** pull the display off, like an instant print. E-paper keeps its picture without power. Put another display on and keep shooting.
- **Or shoot over it:** leave the display on and the next photo replaces it, so one display is enough. Every photo is saved on the camera at full size.
- **Share:** hold the shutter button and the display shows a QR code. Scan it to see every photo in your phone's browser.
- **Slideshow:** while the camera is off, it wakes every hour to show another photo.

No soldering and no wiring: the boards plug into each other, and the camera connects with a ribbon cable.

---

## What you need

| Part | What to get |
|---|---|
| **Raspberry Pi** | Any one: [Pi 3B+](https://link.amazon/B0am0FB8O), [Pi 3A+](https://www.raspberrypi.com/products/raspberry-pi-3-model-a-plus/), [Pi 4B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) or [Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) |
| **Camera** | [Arducam 12MP IMX708 autofocus](https://link.amazon/B05J7C7qA), the 75° lens |
| **Battery** | [PiSugar 3 Plus](https://link.amazon/B01DgiUBF). Its two buttons are the shutter and power |
| **Display** | [Waveshare 3.6" e-Paper HAT+ (E)](https://link.amazon/B0hKlJVjP). One is enough; get more if you want to keep prints |
| **microSD card** | [32 GB](https://link.amazon/B0brHZKUL) or larger |
| **Magnets** (optional) | [6 × 2 mm discs](https://link.amazon/B0evoHkTf), 8 for each display, to stick it on the fridge |
| **Case** | 3D-printed, from the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans) |

As an Amazon Associate I earn from qualifying purchases.

---

## Build it

1. **Print the case.** About 3 hours, with no supports.
2. **Stack the boards.** The Pi screws onto the battery, and the camera plugs in with its ribbon cable.
3. **Press it into the case.** Everything clicks in. No glue.
4. **Install the software** with one command.
5. **Push a display on the back** and take a photo.

<p align="center"><a href="https://syntropylabs.io/products/inkstant-camera-build-plans"><img src="docs/images/build-plans.jpg" width="100%" alt="The Inkstant Camera Build Plans: the guide's cover and two of its step pages"></a></p>

The [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans) have the case files and a PDF guide with a picture of every step.

---

## Install the software

**1.** Write the SD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/):

| Setting | Choose |
|---|---|
| Device | Your Pi. **Raspberry Pi 3** covers the 3B+ and 3A+ |
| Operating system | Raspberry Pi OS (other) → **Raspberry Pi OS Lite (64-bit)** |
| Hostname | `inkstant` |
| Username and password | Your choice |
| Wi-Fi | Your home Wi-Fi and your country |
| SSH | On, with password login |

**2.** Put the card in, turn the camera on, and after two minutes connect from your computer:

```bash
ssh your-username@inkstant.local
```

**3.** Run setup. It takes about 15 minutes, then restarts the camera.

```bash
curl -fsSL https://raw.githubusercontent.com/EnriqueNeyra/inkstant-camera/main/setup.sh | sudo bash
```

When the light stays on, tap **BTN** to take your first photo.

---

## Using Inkstant

### Buttons

Both are on the edge of the PiSugar.

| Button | Do this | What happens |
|---|---|---|
| **BTN** (shutter) | Tap | Take a photo |
| | Hold for 2 seconds | Start or stop sharing |
| **PWR** | Press, then press and hold | Turn on |
| | Hold while on | Turn off |

### The light

| Light | Meaning |
|---|---|
| **Solid** | Ready: tap BTN to take a photo |
| **Slow blink** | Wait: starting, developing, sharing or turning off |
| **Short blink** | Your photo is being taken |
| **Off** | The camera is off |

### Getting your photos

<p align="center"><img src="docs/images/share-phones.jpg" width="100%" alt="The camera showing a QR code and its address, and two phones showing the gallery it opens"></p>

**Hold BTN** and the display shows a QR code. Scan it with your phone's camera to open the gallery in your browser. At home the camera shares over your Wi-Fi. Away, it makes its own.

<p align="center">
  <img src="docs/images/gallery-photos.png" width="30%" alt="The gallery: every photo, by day">
  &nbsp;
  <img src="docs/images/gallery-print.png" width="30%" alt="A photo seen as the display shows it">
  &nbsp;
  <img src="docs/images/gallery-settings.png" width="30%" alt="The gallery's settings">
</p>

In the gallery you can save or delete photos, put any photo back on the display, and change the settings: sleep, the slideshow, Wi-Fi and updates.

> [!NOTE]
> The gallery has no login. While sharing, anyone on the same Wi-Fi can open it.

### If something's wrong

In the gallery, **Settings → Advanced → Setup check** names most problems and how to fix them. If setup stops, it says what to fix, and running it again is safe. The build guide has the full troubleshooting list.

---

## For developers

[SPEC.md](SPEC.md) is the full design record: how the software behaves, every decision, and the sources behind them. [HARDWARE.md](HARDWARE.md) has every part's measurements, for designing a case.

<details>
<summary><b>Commands over SSH</b></summary>

<br>

These work once the software is installed, in developer mode or while sharing at home.

| Command | What it does |
|---|---|
| `sudo inkstant-ctl status` | Battery, camera, display, sharing and storage |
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
<summary><b>How the software is organized</b></summary>

<br>

- **Camera app** (`src/inkstant/camera_app`): runs as `inkstant.service`. It owns the camera (Picamera2), the display, the light, sleep and the battery saver, the slideshow and sharing.
- **Imaging** (`src/inkstant/imaging`): turning a photo into a print (dithering to the display's six colors), and the share screen.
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

The simulator runs the real camera app on fake hardware, with the gallery at `http://localhost:8080` and the display's picture in `sim/display.png`. Type a key and Enter: `b` taps BTN, `h` holds it, `d` double-taps it, `p` presses PWR, `w` starts a slideshow wake, `m` puts a display on or takes it off, `c` plugs the charger in or out, `l 15` sets the battery to 15%, and `q` quits. `--no-module` starts with no print on.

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
| `settle.py` | Focus, exposure and color settling |
| `epd_show.py` | The display: test chart, step timings, no display, pulling it off mid-update |
| `inputs.py` | Display detect and BUSY; `--light` steps through every light pattern |
| `pisugar_probe.py` | PiSugar socket, settings, firmware, clock, alarm, BTN taps, watchdog |
| `poweroff_test.sh`, `wake_cycle.sh`, `boot_timing.sh` | The power cut after shutdown, the slideshow wake, boot-to-ready time |
| `share_e2e.md` | A checklist for sharing with an iPhone and an Android phone |

Results are saved in `/var/lib/inkstant/bench`. `tools/palette_tuner.py` tunes the print colors on the real panel.

</details>

<details>
<summary><b>Publishing a release</b></summary>

<br>

Bump `VERSION`, then push a tag `v<VERSION>` (for example `v1.0.1`). CI runs the tests, builds `inkstant.tar.gz` and `SHA256SUMS` with `tools/build_release.py`, and attaches them to a GitHub release. The setup command installs the latest release, and cameras find it under Settings → Software → Check for updates.

</details>

### Project status

Inkstant is finished and tested. It runs on the Pi 3B+, 3A+, 4B and Zero 2 W.

---

## Credits and license

- The e-paper driver (`src/inkstant/hw/epd.py`) follows Waveshare's [epd3in6e driver](https://github.com/waveshareteam/e-Paper), and keeps their permission notice.
- The battery board runs PiSugar's [pisugar-server](https://github.com/PiSugar/pisugar-power-manager-rs), which the setup script downloads from PiSugar's releases.
- Inspired by other e-paper cameras: Strange Inventions' [*I Invented Digital Film*](https://www.youtube.com/watch?v=9giyTIqTx1w), Cameron Dowd's [ESP32 e-paper Polaroid](https://liliputing.com/this-diy-e-paper-instant-camera-is-like-a-digital-polaroid-for-ephemeral-photos/), and befinitiv's [*Digital Film Cartridge for Analog Cameras*](https://www.youtube.com/watch?v=5DdQN0NVVT0).

Inkstant is free to build, use, change and share for **noncommercial** purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE): for yourself, as a gift, or with a school or club. Selling cameras, kits or the software needs permission; ask in a GitHub issue. Because it limits commercial use, it's "source-available" rather than open source.

The case files in the [Inkstant Camera Build Plans](https://syntropylabs.io/products/inkstant-camera-build-plans) are sold separately and aren't part of this repository. They're for personal, noncommercial use: please don't re-upload or share them.
