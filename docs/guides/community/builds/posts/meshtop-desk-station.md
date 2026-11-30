---
date:
  created: 2026-11-30
categories:
  - Fixed
authors:
  - HamRadioDude
---

# MESHtop: a MeshCore desk station on a 7" touch screen

MESHtop turns an Elecrow CrowPanel Advance 7" (ESP32-S3, 800x480 touch) into a live map and messenger for
MeshCore. It pairs with your own MeshCore companion radio over Bluetooth, and it reads live traffic from a
CoreScope server, so you see what your radio hears and what the whole network hears on one screen.

<!-- more -->

It's free and open source (MIT), by DudeTested (HamRadioDude). The firmware, the case files and the full
beginner's guide are on GitHub: <https://github.com/HamRadioDude/MESHTop>. Video walk-throughs are on
[YouTube](https://www.youtube.com/@DudeTested).

The Chicagoland Mesh CoreScope server is the default, so in our area it works as soon as it's on Wi-Fi.

!!! info "Privacy"
    MESHtop only *reads* from CoreScope. Nothing from your own radio is sent to CoreScope or anywhere else on
    the network. In radio-only mode CoreScope is never contacted at all.

## What it does

- **MAP**: every packet drawn as a streak from the sender, through the repeaters, to whoever heard it. Tap a
  repeater to see who it is, save it or watch it. Day and night modes.
- **FEED**: the same traffic as a list, with filters.
- **CHATTER**: your area's channels as heard by CoreScope's observers. Handy for messages your own radio
  missed. With your radio connected, you can join a channel from here.
- **MY NODES**: your saved nodes, with packets today and how many observers heard them. Watched nodes give a
  pop-up when they go quiet or come back.
- **MESH**: your own radio. Chats and channels with a keyboard, "heard by N repeaters" with the path, people
  and repeaters (login, neighbours, remote admin), trace route, find a route, and your radio's settings.
- **STATUS**: connection, packets per minute, nodes known, the map card and the settings QR code.

## What you need

| Item | Notes |
|---|---|
| Elecrow CrowPanel Advance 7" (ESP32-S3) | The screen. Hardware V1.3, V1.4 or V1.5 (on the board's label). |
| USB-C cable (data, not charge-only) | To install MESHtop from your computer, and to power the panel. |
| MeshCore companion radio (optional) | The companion you already use with the phone app works. Or build a dedicated desk radio: a Seeed XIAO nRF52840 with a Wio-SX1262 fits in the case's radio pod. |
| Antenna for your radio (915 MHz in the US) | Needed for any radio. |
| microSD card (optional) | For offline maps and saved chats. FAT32 or exFAT; 16 GB is plenty. |
| 3D-printed case (optional) | STEP files are in the repository's `case` folder. |

You also need a computer with **Chrome or Edge** for installing, and 2.4 GHz Wi-Fi at your desk. Without a
radio, MESHtop still shows the CoreScope map and channels. Without Wi-Fi, it runs from your radio alone.

!!! warning "Antenna first"
    Never power a radio without its antenna connected.

## Install MESHtop on the panel

1. Download the latest release from the [Releases page](https://github.com/HamRadioDude/MESHTop/releases):
    - a **new panel**: `meshtop-vX.Y.Z-FULL-at-0x0.bin`
    - **updating** a panel that already runs MESHtop: `meshtop-vX.Y.Z-UPDATE-at-0x10000.bin`
2. Plug the panel into your computer with the USB-C cable.
3. Open a web flasher in Chrome or Edge:
   [Adafruit WebSerial ESPTool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/) or
   [esptool-js](https://espressif.github.io/esptool-js/).
4. Click **Connect** and pick the panel's port (often "USB Serial" or "CH340").
5. Set the address and choose the file:

    | Installing | Address (offset) | File | Erase first? |
    |---|---|---|---|
    | New panel | `0x0` (type `0`) | FULL file | Yes, it's a good idea |
    | Update | `0x10000` (type `10000`) | UPDATE file | **No.** Erasing wipes your settings |

6. Click **Program** and wait for it to finish (a minute or two), then unplug and replug the panel.

!!! warning "Get the address right"
    Some flashers start at `0x1000`, which leaves the panel restarting over and over ("Invalid image block,
    can't boot"). If that happens, erase and flash the FULL file at `0x0`.

## First start

1. **Wi-Fi.** The panel shows *Welcome to MESHtop* with a list of networks. Tap yours and type the password on
   the screen keyboard. No Wi-Fi at your desk? Tap **Use without Wi-Fi (radio only)**.
2. The panel connects, sets its clock and starts loading the map. The first load of nodes can take a minute.
3. **Your area.** Go to **STATUS** and scan the settings QR code with your phone, or type the address shown into
   a browser on the same Wi-Fi. On the settings page set:
    - **Area**: your city, zip code, or "lat, lon"
    - **Radius**: how many miles around it to watch
    - **CoreScope server**: Chicagoland is the default. Other regions are in the list, and **Not listed: enter
      it here** takes any CoreScope address.
    - **Time zone**, **theme**, **dimming** and **alerts**
4. Press **Save**.

## Connect your MeshCore radio (optional)

You can use the companion you already have (the one paired with your phone app) or a dedicated radio for the
desk. The steps are the same. A companion radio talks to one device at a time, so the panel and the phone app
take turns.

1. Your radio needs the **Companion Radio (BLE)** firmware. Install it from
   [flasher.meshcore.io](https://flasher.meshcore.io) if it doesn't have it.
2. **Disconnect the radio from the MeshCore phone app**, or turn off your phone's Bluetooth.
3. On the panel, open **MESH** and tap **Find my radio**. It connects using the radio's Bluetooth PIN
   (MeshCore's default is 123456). If you changed your radio's PIN, tap **Change PIN** and enter yours.
4. Once it says the radio is connected, the setup guide walks you through your name, region preset and saying
   hello to the mesh.

!!! info "The phone app and MESHtop"
    The phone app won't show messages you sent from MESHtop: the radio doesn't keep a copy of what it sends.
    With an SD card in the panel, everything you send and receive through it is saved on the card.

## Offline maps (optional)

Offline maps make zooming instant and keep the map working without internet.

1. **Set the switches.** The microSD slot shares wiring with other features, chosen by the small switches on
   the back of the board. The card needs **S1 = 1**. If the panel says "no card found", check these first.
2. **Make a map pack.** Install [Node.js](https://nodejs.org) (the LTS version) on your computer, download the
   map pack maker (`tools/mappack` in the repository), and double-click **make-my-map-pack**. It asks where and
   how many miles around, then draws the maps on your computer from OpenStreetMap data.
3. Copy the **`maps`** folder it makes to the top level of the microSD card.
4. Put the card in the panel and restart it. **STATUS > Map card** should list your pack.

Even without a pack, map tiles the panel downloads while online are saved to the card.

## Print the case (optional)

The panel is bolted in through its own corner holes, so nothing rattles and there are no clips to break.

- **No supports needed** on any part. 0.2 mm layers, 3 walls, 20 % infill.
- **Material:** PLA is fine indoors. PETG or ASA if it will sit somewhere hot or sunny.
- **Hardware:** 4 × M3 × 25 mm countersunk screws, 4 × plain M3 hex nuts, 2 × M3 × 10 mm and 2 × M3 × 8 mm pan
  or socket head screws.

Assembly steps and the parts list are in the
[full guide](https://github.com/HamRadioDude/MESHTop/blob/main/GUIDE.md#2-print-and-assemble-the-case-optional).

## Troubleshooting

| Problem | What to try |
|---|---|
| The panel keeps restarting after install | Flashed at the wrong address. Erase, then flash the FULL file at `0x0`. |
| Settings gone after an update | The flasher erased first. For updates, flash the UPDATE file at `0x10000` without Erase. |
| "No card found" | Check the switches, and that the card is FAT32 or exFAT. |
| The radio won't connect | Disconnect it from the phone app, check the PIN, and restart the panel. Make sure the radio has Companion Radio **(BLE)** firmware. |
| CONNECTING for a long time | The panel can't reach the CoreScope server. Check the server address on the settings page and your internet. The map and your radio still work. |
| Wi-Fi keeps dropping | MESHtop needs 2.4 GHz Wi-Fi. Restarting the router often clears it. |

Found a bug or have an idea? Open an issue on
[GitHub](https://github.com/HamRadioDude/MESHTop/issues) with your MESHtop version (shown on STATUS) and what
happened.
