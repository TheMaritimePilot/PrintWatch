# PrintWatch

A full-screen dashboard for Bambu Lab printers (built for two P1S printers) that turns an
Android tablet into a dedicated printer monitor and control panel.

It is completely self-contained: the app talks **directly to your printers over your own
network**. There is no server, no Home Assistant, no kiosk browser and no Bambu cloud in between.

![Dashboard](docs/dashboard.png)

![Filament library](docs/filament.png)

## What it shows and does

- **Live camera** of each printer (tap it for full screen)
- **Model preview** of what is printing, plus the **filament the job uses** (type, colour, grams)
- **Progress**, layer *x / y*, time left and the **clock time it will be ready**
- Nozzle and bed temperature, part / aux / chamber fan speeds, speed mode
- **AMS**: every slot's colour, material and remaining %, the active slot highlighted,
  AMS temperature and humidity
- Errors and HMS warnings, and the reason for a pause (e.g. filament runout)
- **Controls**: chamber light, pause / resume, stop (with confirmation), speed mode
  (Silent / Standard / Sport / Ludicrous), set nozzle and bed temperature, set fan speeds
- **Watch from your phone or computer**: switch on "Share the dashboard" in settings and open the
  address it shows (`http://<tablet address>:8080`). You get the same dashboard with live cameras;
  the tablet passes the pictures on, so any number of devices can watch at once. View-only unless
  you set a PIN; then the light, pause, stop, speed and temperature buttons work too (5 wrong PINs
  lock it for 5 minutes). Away from home: install [Tailscale](https://tailscale.com) on the tablet
  and the phone and use the 100.x address. Only home-network and Tailscale addresses are accepted.
- **Multicolour with the external spool** ("Meerkleurig met externe" in Bambu Studio): PrintWatch reads
  the filament changes from the print file and shows "Swap 2 of 6 · next: black TPU at layer 1 · in
  about 4 min". When the printer stops for a change, a banner says which colour to load, the light
  flashes and the tablet beeps; "Which spool?" records the spool you load, so each colour's grams
  are taken off the right spool. (Start these prints from Bambu Studio for now.)
- **Print from the SD card**: every job you send from Bambu Studio / OrcaSlicer is stored on the
  printer. The **Files** button lists those files; pick one, choose the plate, check which AMS slot
  or external spool feeds each colour (suggested automatically, with a warning when a spool may
  run out), and start the print from the tablet. No slicing on the tablet needed.
- **Filament library** (like Spoolman, built in):
  - add spools from a catalogue of 85+ brands and thousands of colours, or enter your own
  - every spool has a location: a printer's AMS slot, its external spool holder, the shelf, or your own places
  - after each print the grams used (read from the print file) are subtracted from the right spool;
    a stopped print only counts the part that was printed
  - Bambu spools with an RFID chip are recognised and added automatically
  - weigh a spool on a kitchen scale to correct the amount; low spools are shown in orange
  - print history with grams and cost per print
  - **edit the library from your computer**: switch it on in settings and open the address it shows
    (`http://<tablet address>:8080`) in a browser on the same network
- Plays a sound when a print finishes, fails or pauses
- Dims the screen when nothing is printing; the first tap only wakes it up
- Starts straight into the dashboard when the tablet boots (it acts as the tablet's home screen)
- **Updates itself** from this repository's releases (checks every 6 hours, or on demand in
  settings). On Android 12+ that happens without a tap once *Install unknown apps* is allowed
  for PrintWatch; older Android versions ask for one tap to confirm.

## Install on the tablet

1. On the tablet, open this link to download the newest version:
   **https://github.com/TheMaritimePilot/PrintWatch/releases/latest/download/PrintWatch.apk**
2. Open it. Android asks to allow installing from this source: allow it, then install.
3. Open **PrintWatch**. The settings screen appears: enter each printer's
   **name, IP address, serial number and access code** and tap **Save**.
4. **Make it the home screen**, so the tablet boots into it and the Home button always returns to it:
   press the tablet's **Home** button, choose **PrintWatch**, and tap **Always**.
   (Or: Android Settings → Apps → Default apps → Home app → PrintWatch.)

Tips for a wall-mounted tablet:
- Android Settings → Display → Screen timeout doesn't matter: PrintWatch keeps the screen on itself.
- Remove the lock screen (Settings → Security → Screen lock → None), so it boots straight in.
- Keep the tablet on a charger. Many tablets have a "protect battery / limit to 85%" option: turn it on.

**Getting out again:** tap the gear (top right) → *Change home app* or *Android settings*.

## Where to find the printer details

On the printer's screen:
- **Settings → WLAN**: *IP* and *Access Code*
- **Settings → Device**: *Printer* = the serial number (starts with `01P…`)

Give each printer a fixed IP address (a "DHCP reservation") in your router, so the address
never changes.

### LAN Only Mode and Developer Mode

PrintWatch uses the printer's local network connection (the same one Bambu Studio uses in LAN mode).

- **Viewing status and camera** normally works with LAN Only Mode on or off.
  If a printer stays *Offline* with LAN Only Mode **off**, switch it **on**.
- **Controls** (pause, stop, light, temperatures…): recent Bambu firmware only accepts commands
  from third-party apps when **LAN Only Mode** *and* **Developer Mode** are switched on in the
  printer's settings. Developer Mode disconnects the printer from the Bambu cloud and the
  Bambu Handy app; Bambu Studio / OrcaSlicer in LAN mode keep working.

## Filament catalogue

The spool catalogue comes from [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) by Donkie
(MIT license, see `app/src/main/assets/web/catalog-LICENSE.txt`). Every GitHub build refreshes it;
to refresh it by hand:

```bash
git clone --depth 1 https://github.com/Donkie/SpoolmanDB /tmp/SpoolmanDB
```

```bash
python3 tools/build_catalog.py /tmp/SpoolmanDB
```

## Troubleshooting

- **Camera unavailable**: the P1S camera serves only **one viewer at a time**. If the camera view
  is open in Bambu Studio, OrcaSlicer, Bambu Handy or Home Assistant, close it there; PrintWatch
  reconnects by itself within 30 seconds.
- **Printer offline**: check the IP address and access code, and try LAN Only Mode on.
- **Buttons do nothing**: turn on LAN Only Mode and Developer Mode on the printer (see above).

## How it works

| Port | Protocol | Used for |
|------|----------|----------|
| 8883 | MQTT over TLS (user `bblp`, password = access code) | live status and commands |
| 6000 | TLS JPEG stream | the chamber camera (P1 / A1 series) |
| 990  | implicit FTPS | downloads the job's `.3mf` once per print for the preview image and filament usage |

The code is small and has no third-party libraries:

- `app/src/main/java/dev/printwatch/`
  - `MiniMqtt.java`: a minimal MQTT 3.1.1 client
  - `PrinterConnection.java`: one printer: status, commands, camera, auto-reconnect
  - `ModelFetcher.java` + `TlsInputStream.java`: FTPS download and 3MF parsing
  - `MainActivity.java`: full-screen home-screen activity hosting the dashboard
- `app/src/main/assets/web/`: the dashboard itself (HTML / CSS / JavaScript).
  Open `index.html` in a desktop browser to see it with demo data, handy for tweaking the look.

## Building

GitHub builds the APK on every push to `main` and publishes it as a new release
(`v1.0.<build number>`). The app on the tablet picks it up by itself.

To build yourself, install Android Studio (or the Android SDK + JDK 17) and run:

```bash
./gradlew assembleRelease
```

The APK lands in `app/build/outputs/apk/release/app-release.apk`.

Signing: `keystore/printwatch.jks` is protected by a password that is not in the repository.
GitHub reads it from the `KEYSTORE_PASSWORD` secret (Settings → Secrets and variables → Actions).
For a local build put `printwatch.keystorePassword=...` in `local.properties`. Without it the
build still works but is signed with a debug key, so it can't update the installed app.

## Testing without a printer

`tools/fake_printer.py` pretends to be a P1S (MQTT, camera and FTPS, all over TLS):

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj "/CN=fake"
```

```bash
python3 tools/fake_printer.py --cert cert.pem --key key.pem --host 0.0.0.0
```

Then add a printer in PrintWatch with your computer's IP, serial `01P00A000000001` and access code `12345678`.
