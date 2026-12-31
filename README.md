# pico-pcePlus

## Introduction

**pico-pcePlus** is a PC Engine / TurboGrafx-16 emulator for RP2350-based microcontrollers. It is built on the [pce-go](https://github.com/ducalex/retro-go) emulation core from retro-go by ducalex, integrated with the video, audio, menu, and SD card framework from [pico-infonesPlus](https://github.com/PicoPlus-devel/pico-infonesPlus). Besides HDMI, LCD screens are supported, starting with the [Fruit Jam Touch Deck](#fruit-jam-touch-deck) and the [PicoPocket handhelds](#picopocket-and-picopocket-royale).


> [!IMPORTANT]
> An **RP2350** board is required. The original RP2040 (Pico 1) is not supported.

This project is part of a family of Raspberry Pi Pico emulator projects:

- NES: [pico-infonesPlus](https://github.com/PicoPlus-devel/pico-infonesPlus)
- Sega Master System / Game Gear: [pico-smsplus](https://github.com/PicoPlus-devel/pico-smsplus)
- Game Boy / Game Boy Color: [pico-peanutGB](https://github.com/PicoPlus-devel/pico-peanutGB)
- Sega Mega Drive / Genesis: [pico-genesisPlus](https://github.com/PicoPlus-devel/pico-genesisPlus)

## Screenshots

<table>
  <tr>
    <td><img width="400" alt="The list of games, with the box art and details of Akumajou Dracula X - Chi no Rondo beside it" src="assets/screenshots/list.png" /></td>
    <td><img width="400" alt="The settings menu over a running game" src="assets/screenshots/settings.png" /></td>
  </tr>
  <tr>
    <td align="center">Game list with box art</td>
    <td align="center">Settings over the running game</td>
  </tr>
  <tr>
    <td><img width="400" alt="The splash screen, with a game playing on a television" src="assets/screenshots/splash.png" /></td>
    <td><img width="400" alt="Akumajou Dracula X - Chi no Rondo on the emulator" src="assets/screenshots/game.png" /></td>
  </tr>
  <tr>
    <td align="center">Splash screen</td>
    <td align="center">Akumajou Dracula X - Chi no Rondo</td>
  </tr>
</table>

The menu is described under [Graphical menu](#graphical-menu).

***

## Getting started

1. **Choose a configuration.** [Possible configurations](#possible-configurations) lists the supported boards, with the file name for each and a link to its setup instructions. CD-ROM² and SuperGrafx games need a board with PSRAM.
2. **Flash the emulator.** Download the `.uf2` for your configuration from the [Releases](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest) page; the table at the end of that page gives the file name for each board. Hold BOOTSEL, connect the board over USB, and copy the `.uf2` onto the `RP2350` drive that appears.
3. **Prepare the SD card.** Format a microSD card as FAT32 (recommended) or exFAT. Copy the HuCard games (`.pce`) to `/roms/PCE` and the CD games to `/roms/PCE/CD`. Subfolders are supported. CD games need a BIOS file in `/bios/` as well; see [CD-ROM² BIOS](#cd-rom-bios). The games and the BIOS are not part of this project, and holding the rights to them is the user's responsibility.
4. **Add metadata (optional).** The metadata pack adds box art and information about the games; see [Metadata](#metadata).
5. **Play.** Insert the card, connect a controller and power on the board. In the menu, **UP** and **DOWN** choose a game, **A** starts it, **START** shows information about it, and **SELECT** opens the settings menu. During a game, **SELECT** + **START** (RUN) opens the settings menu, which also has the entry to quit the game. Quit a CD game before switching off the board: its saves are written to the SD card at that moment. The last 20 games that were started are kept in a [recently played list](#recently-played-games), one button press away in the menu.

***

## What it emulates

- **HuCard ROMs** — Standard PC Engine / TurboGrafx-16 cartridge dumps (`.pce`) are loaded directly from the SD card.
- **SuperGrafx (SGX)** — SuperGrafx titles are recognised and dispatched to the second VDC. SuperGrafx support requires PSRAM, and the board must run at 384 MHz to reach the correct framerate and audio. This is only possible on configurations that use HSTX for video, such as the Adafruit Fruit Jam. On these boards, selecting a SuperGrafx game in the file browser switches the board to 384 MHz, and selecting another game switches it back; the board restarts each time. With **Overclock** on, the board stays at 384 MHz. PicoDVI configurations like the Waveshare RP2350 PiZero need an exact system clock of 252 MHz to produce 60 fps, which leaves no headroom to overclock for SuperGrafx. On those boards SuperGrafx games run at a reduced framerate and without audio.
- **CD-ROM²** — CD-ROM² and Super CD-ROM² games are supported, including CD-DA audio playback and ADPCM streaming. CD-ROM² playback requires PSRAM and a System Card BIOS supplied by the user.
- **Audio CDs** — Regular music CDs can be played with the CD player built into the System Card BIOS. Put a CUE/BIN or CHD image of a music CD on the SD card and start it like a CD game: the track list appears and playback, track skip, pause and the level meters all work.
- **Save states** — Manual save and load slots are available through the in-game menu. An optional auto-save mode stores a state when the game exits and offers to resume it the next time the same ROM is launched. State files are stored on the SD card under `/savestates/PCE/<CRC32>/`.
- **USB drive mode** — The SD card can be shown on a PC over USB from the settings menu, so files can be copied without removing it from the console. See [USB drive mode](#usb-drive-mode).
- **Backup RAM (BRAM)** — CD-ROM² games that use the System Card's BRAM (for in-game save data) have it persisted automatically alongside the save states.

| | |
|---|---|
| <img width="400" height="225" alt="Screenshot 2026-07-02 18-17-33" src="https://github.com/user-attachments/assets/3aaf8609-8a22-4ae2-a30c-a1245db6fa3a" /> | <img width="400" height="225" alt="Screenshot 2026-07-02 18-17-44" src="https://github.com/user-attachments/assets/bbe11c91-2d1c-44f4-a0e9-f58433475f68" /> |
| <img width="400" height="225" alt="Screenshot 2026-07-02 18-18-06" src="https://github.com/user-attachments/assets/2f5dfe78-1ea8-436e-95e6-ad5b10b90735" /> | <img width="400" height="225" alt="Screenshot 2026-07-02 18-19-17" src="https://github.com/user-attachments/assets/96554ffc-37d1-4015-b2ee-121e8e68d36f" /> |
| <img width="400" height="225" alt="Screenshot 2026-07-02 18-22-44" src="https://github.com/user-attachments/assets/e6fcf7a5-3775-474e-b86a-a0625ae8d9a3" /> | <img width="400" height="225" alt="Screenshot 2026-07-02 18-32-00" src="https://github.com/user-attachments/assets/240948c6-d0eb-48b1-a7b8-efcc7d5ab4f7" /> |



***

## CD-ROM² disc formats

Two disc-image formats are accepted:

- **CUE/BIN** — Uncompressed CD images. This is the recommended format.
- **CHD** — Compressed disc images (MAME's CHD format). CHD images are decompressed sector-by-sector at run time and are therefore generally slower than CUE/BIN. They are useful when SD card space is limited; otherwise CUE/BIN is preferred.

Each disc image (and its associated tracks for CUE/BIN) should be placed in its own folder on the SD card.

> **Note on SD card speed:** CD playback is sensitive to SD card speed, especially when using CHD images that must be decompressed in real time. v0.2 reduced the impact considerably, but a slow or aging card can still cause occasional stutter or audio glitches; a faster card resolves it.

## Known issues

- **Ginga Fukei Densetsu Sapphire** stutters during gameplay: the picture updates at
  roughly half rate in busy scenes. Emulation keeps full speed and audio is
  unaffected. The board needs more time per frame than one frame allows, and the
  emulated CPU accounts for the difference. Overclocking to 384 MHz improves matters
  but does not remove it. No other CD game is known to be affected. See
  [issue #17](https://github.com/PicoPlus-devel/pico-pcePlus/issues/17).

***

## Hardware requirements

The emulator runs on RP2350-based boards in two configurations:

- **RP2350 without PSRAM** — Supports HuCard ROMs, save states, and metadata display.
- **RP2350 with PSRAM** — In addition to the above, enables SuperGrafx titles, CD-ROM² playback (CUE/BIN or CHD), Backup RAM persistence, and audio recording.

For board-by-board wiring, supported display modes, and which UF2 file to flash, refer to the [pico-infonesPlus documentation](https://github.com/PicoPlus-devel/pico-infonesPlus#setup). The set of supported boards and their pinouts is identical between the two projects.

This includes the [Olimex RP2040-PICO-PC](https://www.olimex.com/Products/MicroPython/PICO/RP2040-PICO-PC/) with a Raspberry Pi Pico 2, which plays sound through HDMI and its audio jack at the same time; see [Olimex RP2040-PICO-PC](https://github.com/PicoPlus-devel/pico-infonesPlus#olimex-rp2040-pico-pc).

The [Pico Computer 3](https://github.com/UKTailwind/Pico-Computer-3) is supported as well. It has PSRAM on the board, and up to two NES or SNES controllers and a Wii Classic controller connect to its I/O header; see [Pico Computer 3](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3). Support for this board is new, and its pin assignment may still change.

The [PCB for the Waveshare RP2350-PiZero](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero), designed by Liu Szuping ([szuping](https://github.com/szuping)), is supported as well. Video goes through the HDMI port of the PCB, and sound through HDMI, or through the audio jack with *External Audio* in the settings menu. Up to two NES or SNES controllers connect to the controller ports of the PCB, or Bluetooth controllers through an ESP32 module running [BlueRetro](https://github.com/darthcloud/blueretro) in its socket. PSRAM is optional and has to be soldered onto the RP2350-PiZero. With *Overclock* on, some TVs and monitors lose the picture for a few seconds at a time during CD-ROM² games, while others show it without interruption; this is a limitation of the RP2350-PiZero at 384 MHz. At the default 252 MHz, and with HuCard games, this does not occur. The PCB design is not yet available.

The Adafruit Fruit Jam can also be used with the [Fruit Jam Touch Deck 2.8"](https://www.adafruit.com/product/6562) display instead of a monitor; see [Fruit Jam Touch Deck](#fruit-jam-touch-deck).

The emulator also runs on the PicoPocket and PicoPocket Royale handhelds, with their own display, buttons and speaker; see [PicoPocket and PicoPocket Royale](#picopocket-and-picopocket-royale).

A board and its breakouts can also be built into a finished little console on one of the [custom PCBs](#custom-pcbs).

### Possible configurations

The binaries are on the [Releases](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest) page.

| Configuration | Binary | Setup |
| --- | --- | --- |
| Adafruit Fruit Jam | `picopcePlus_AdafruitFruitJam_arm_piousb.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#adafruit-fruit-jam) |
| Adafruit Fruit Jam with the Fruit Jam Touch Deck 2.8" | `picopcePlus_AdafruitFruitJamTouchDeck_arm_piousb.uf2` | [Fruit Jam Touch Deck](#fruit-jam-touch-deck) |
| Adafruit Metro RP2350 | `picopcePlus_AdafruitMetroRP2350_arm.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#adafruit-metro-rp2350) |
| [Adafruit Feather RP2350](https://www.adafruit.com/product/6130) with HSTX Port, a TLV320DAC3100 I2S DAC and a microSD breakout | `picopcePlus_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2` | — |
| Adafruit DVI Breakout and microSD breakout on a breadboard, or the [PicoNES PCB](#picones-pcb), with a Raspberry Pi Pico 2, Pico 2 W or Pimoroni Pico Plus 2 | `picopcePlus_AdafruitDVISD_pico2_arm.uf2` | [Breadboard](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-with-adafruit-hardware-and-breadboard), [PCB](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-raspberry-pi-pico-or-pico-2-and-pimoroni-pico-plus-2) |
| Pimoroni Pico DV Demo Base with a Raspberry Pi Pico 2, Pico 2 W or Pimoroni Pico Plus 2 | `picopcePlus_PimoroniDVI_pico2_arm.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-for-pimoroni-pico-dv-demo-base) |
| Waveshare RP2350-PiZero | `picopcePlus_WaveShareRP2350PiZero_arm_piousb.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#waveshare-rp2040rp2350-pizero-development-board) |
| PCB for the Waveshare RP2350-PiZero, designed by Liu Szuping | `picopcePlus_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero) |
| Waveshare RP2350-Zero on the [PicoNES Mini PCB](#picones-mini-pcb) | `picopcePlus_WaveShareRP2350ZeroWithPCB_arm.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2040rp2350-zero) |
| Waveshare RP2350-USB-A on the [PicoNES Micro PCB](#picones-micro-pcb) | `picopcePlus_WaveShare2350USBA_arm_piousb.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-usb-a) |
| PicoPocket and PicoPocket Royale handhelds with a Raspberry Pi Pico 2 | `picopcePlus_PicoPocket_arm.uf2` | [PicoPocket](#picopocket-and-picopocket-royale) |
| Olimex RP2040-PICO-PC with a Raspberry Pi Pico 2 | `picopcePlus_OlimexPicoPC_arm.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#olimex-rp2040-pico-pc) |
| Pico Computer 3 | `picopcePlus_PicoComputer3_arm.uf2` | [Setup](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3) |
| SpotPear HDMI with a Raspberry Pi Pico 2 or Pico 2 W | `picopcePlus_SpotpearHDMI_pico2_arm.uf2` | [Spotpear](https://spotpear.com/index/product/detail/id/1207.html) |
| Murmulator M1 with a Raspberry Pi Pico 2 or Pico 2 W | `picopcePlus_MurmulatorM1_pico2_arm.uf2` | [murmulator.ru](https://murmulator.ru) |
| Murmulator M2 | `picopcePlus_MurmulatorM2_arm.uf2` | [murmulator.ru](https://murmulator.ru) |

***

## Custom PCBs

Four community PCB designs turn a supported board and its breakouts into a small console. Nothing changes in the firmware: flash the binary for that configuration. Parts lists, ordering instructions, assembly notes, the pin assignment, the 3D-printed cases and the older design versions are described in the [PCB README](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md). The Gerber files are attached to every [release](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest) of this project.

| Design | Picture | Controller ports | Board it carries | Build | Designed by |
| --- | --- | --- | --- | --- | --- |
| [PicoNES v2.6](#picones-pcb) | <img src="https://raw.githubusercontent.com/PicoPlus-devel/pico_shared/main/PCB/images/picones_v2.6_assembled.jpg" width="240" alt="PicoNES v2.6 with a Pimoroni Pico Plus 2"><br><sub>See note</sub> | 2 × NES | Pico 2, Pico 2 W or Pimoroni Pico Plus 2 | `-c2` | [John Edgar Park](https://twitter.com/johnedgarpark) |
| [PicoNES v2.8](#picones-pcb) | <img src="https://raw.githubusercontent.com/PicoPlus-devel/pico_shared/main/PCB/images/picones_v2.8s_assembled.jpg" width="240" alt="PicoNES v2.8 with SNES controller ports"><br><sub>See note</sub> | 2 × SNES | Pico 2, Pico 2 W or Pimoroni Pico Plus 2 | `-c2` | [John Edgar Park](https://twitter.com/johnedgarpark) |
| [PicoNES Mini](#picones-mini-pcb) | <img src="https://github.com/user-attachments/assets/13933b1d-af00-402e-a0a0-8456de4a82da" width="240" alt="PicoNES Mini"> | 2 × NES | Waveshare RP2350-Zero | `-c6` | [Gavin Knight](https://github.com/DynaMight1124) |
| [PicoNES Micro](#picones-micro-pcb) | <img src="https://github.com/user-attachments/assets/59c8a31b-dc3e-47b0-8ffb-89e1eab2a75b" width="240" alt="PicoNES Micro"> | None, USB controller only | Waveshare RP2350-USB-A | `-c9` | [Gavin Knight](https://github.com/DynaMight1124) |

> [!NOTE]
> The PicoNES v2.6 and v2.8 are shown with a Pimoroni Pico Plus 2. A Raspberry Pi Pico 2 or Pico 2 W can also be fitted.

A fifth design, the [PCB for the Waveshare RP2350-PiZero](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero) by Liu Szuping, is supported by the emulator, but the design is not yet available.

| <img src="assets/WaveShareRP2350PiZeroLiuPCB_top.jpg" width="380" alt="The PCB seen from above, with the RP2350-PiZero, the ESP32 module, two NES and two SNES controller ports"> | <img src="assets/WaveShareRP2350PiZeroLiuPCB_inuse.jpg" width="380" alt="The PCB in use, with a DualShock 4 controller"> |
|:--:|:--:|
| <img src="assets/WaveShareRP2350PiZeroLiuPCB_side.jpg" width="380" alt="The PCB seen from the side"> | <img src="assets/WaveShareRP2350PiZeroLiuPCB_front.jpg" width="380" alt="The front of the PCB, with its HDMI port below the RP2350-PiZero"> |

The PicoNES and PicoNES Mini both have two controller ports, so the second player of a two-player PC Engine game has a pad; the PicoNES Micro is a single-controller design.

> [!IMPORTANT]
> The PicoNES also fits an original RP2040 Pico, and the PicoNES Mini exists in an RP2040-Zero flavour. Neither is of use here — this emulator requires an RP2350.

Of these boards, only the Pimoroni Pico Plus 2 on the PicoNES has PSRAM. That is what CD-ROM² games, SuperGrafx titles and audio recording need; on a Pico 2, a Waveshare RP2350-Zero or a Waveshare RP2350-USB-A the emulator plays HuCard ROMs.

> [!NOTE]
> Sellers on AliExpress have copied the PicoNES design and sell ready-made boards. For questions about those, contact the seller.

### PicoNES PCB

The PicoNES PCB carries the microcontroller board, the DVI and microSD breakouts and two controller ports. It comes in two versions, which differ only in the controller ports: **v2.6** with NES controller ports and **v2.8** with SNES controller ports.

A Pico 2 or Pico 2 W can be soldered flat onto the PCB or mounted on male pin headers. A [Pimoroni Pico Plus 2](https://shop.pimoroni.com/products/pimoroni-pico-plus-2?variant=42092668289107) must be mounted on pin headers, because the SP/CE connector on its back prevents it from lying flat. Optional female socket headers, soldered into the PCB, let the board be plugged in and swapped without desoldering.

Controllers on the two GPIO controller ports:

- **v2.8:** original SNES controllers plug in directly.
- **v2.6:** NES controllers plug in directly. A plain NES controller has no Button3, so it cannot open the [recently played list](#recently-played-games) directly; use the settings menu entry instead. A SNES controller works as well and is the better choice, but needs a [SNES-to-NES adapter cable](https://nl.aliexpress.com/item/1005007923169070.html) or [one you make yourself](http://www.neshq.com/hardmods/snes_to_nes_controller.txt), one per port.

Populate both ports to give player 2 a pad.

The parts lists and assembly notes are in the PCB README: [PicoNES v2.6](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md#picones-v26-nes-controller-ports) and [PicoNES v2.8](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md#picones-v28-snes-controller-ports).

| NES controller ports (v2.6) | SNES controller ports (v2.8) |
| --------------------------- | ---------------------------- |
| <img src="https://raw.githubusercontent.com/PicoPlus-devel/pico_shared/main/PCB/images/picones_v2.6_assembled.jpg" width="400" alt="PicoNES v2.6 with NES controller ports"> | <img src="https://raw.githubusercontent.com/PicoPlus-devel/pico_shared/main/PCB/images/picones_v2.8s_assembled.jpg" width="400" alt="PicoNES v2.8 with SNES controller ports"> |

#### Which binary to flash

`picopcePlus_AdafruitDVISD_pico2_arm.uf2`, for the Pico 2, the Pico 2 W and the Pimoroni Pico Plus 2 alike. The Pimoroni Pico Plus 2 needs no separate build: the emulator reads the real flash size from the chip at boot and detects PSRAM at runtime, so the same image adapts to whichever board is plugged in.

#### 3D printed case

Gavin Knight ([DynaMight1124](https://github.com/DynaMight1124)) designed an NES-like case for the v2.6 PCB: [thingiverse.com/thing:6689537](https://www.thingiverse.com/thing:6689537). It does not fit the v2.8 PCB. Two top covers are available, one with a button that presses the BOOTSEL button for firmware updates and one without. All parts are shown in the [PCB README](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md#3d-printed-case). For questions about the case, please contact the designer on the Thingiverse page.

> [!IMPORTANT]
> If the board is mounted with male headers, download the **latest** top cover. Headers raise the board, and only the newest cover leaves room for the USB cable — the older ones assume a Pico soldered flat onto the PCB.

| Top cover | Base |
| --------- | ---- |
| <img src="https://github.com/user-attachments/assets/c6205db3-580e-41e9-83e4-66c9534c6519" width="380" alt="Top cover"> | <img src="https://github.com/user-attachments/assets/256bbd1b-b6db-485d-a59c-fd22fd017887" width="380" alt="Base with the PCB fitted"> |

### PicoNES Mini PCB

The PicoNES Mini, by Gavin Knight ([DynaMight1124](https://github.com/DynaMight1124)), is a smaller PCB for a Waveshare RP2350-Zero, with two NES controller ports. It uses cheaper components that are harder to solder, and is recommended only for builders with good soldering skills.

Flash `picopcePlus_WaveShareRP2350ZeroWithPCB_arm.uf2`. The RP2350-Zero has no PSRAM, so this build plays HuCard ROMs.

The parts list and build instructions are in the [Instructables guide, step 1](https://www.instructables.com/PicoNES-RaspberryPi-Pico-Based-NES-Emulator/#step1). See also [PicoNES Mini](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md#picones-mini-waveshare-rp2040-zero--rp2350-zero) in the PCB README. The 3D-printed case is available on [Thingiverse](https://www.thingiverse.com/thing:7041536).

<img src="https://github.com/user-attachments/assets/732384bd-062d-43ca-97cb-a16a39607c41" width="480" alt="PicoNES Mini in its 3D-printed case">

### PicoNES Micro PCB

The PicoNES Micro, by Gavin Knight ([DynaMight1124](https://github.com/DynaMight1124)), is a very small PCB for the Waveshare RP2350-USB-A, for one player with a USB controller. It uses 0603-size SMD components and requires micro-soldering skills.

Flash `picopcePlus_WaveShare2350USBA_arm_piousb.uf2`. The game controller plugs into the USB-A port; the USB-C port is for power and for flashing the firmware. The RP2350-USB-A has no PSRAM, so this build plays HuCard ROMs, and the driver recognises only one USB controller, so two-player games cannot be played on it.

The parts list, build instructions and case are in the [Instructables guide, steps 2 and 3](https://www.instructables.com/PicoNES-RaspberryPi-Pico-Based-NES-Emulator/#step2). See also [PicoNES Micro](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md#picones-micro-waveshare-rp2350-usb-a) in the PCB README.

<img src="https://github.com/user-attachments/assets/1d6051f2-1393-40e1-aad0-e39ffb7717a0" width="480" alt="PicoNES Micro in its 3D-printed case">

***

## Fruit Jam Touch Deck

<img src="assets/TouchDeck.jpg" width="400" alt="The Fruit Jam Touch Deck 2.8-inch display (Rev A) on a Fruit Jam">

The [Adafruit Fruit Jam Touch Deck 2.8"](https://www.adafruit.com/product/6562) is a 320x240 display that plugs onto the Fruit Jam and is used instead of a monitor. There is no HDMI output. Flash `picopcePlus_AdafruitFruitJamTouchDeck_arm_piousb.uf2` instead of the Fruit Jam binary.

- **Screen Mode** in the settings menu offers three views: **Original** shows the game at its original size, **8:7** widens a 256-pixel-wide picture to 288 pixels, as the 8:7 modes do on HDMI, and **Full width** stretches it across the whole display. SELECT + UP/DOWN cycles the same views. Games that use a resolution wider than 256 pixels are always shown at their original size. There are no scanlines.
- The Fruit Jam has PSRAM, so SuperGrafx and CD-ROM² games are supported as on the Fruit Jam with HDMI, including the switch to 384 MHz for SuperGrafx games and the **Overclock** setting.
- Scanline Type, Display Mode, External Audio and Overscan fix in menu are not offered: the display has no scanlines and no overscan, and sound always comes from the speaker or the headphone jack of the Fruit Jam. The framerate overlay shows no video resync count.
- The touch screen and the buttons of the Touch Deck are not used.
- The USB-C port of the Fruit Jam appears on a computer as a serial port that carries the emulator's log messages, and in [USB drive mode](#usb-drive-mode) also as a drive.

***

## PicoPocket and PicoPocket Royale

| PicoPocket | PicoPocket Royale |
|:--|:--|
| <img src="assets/PicoPocket.jpg" height="320" alt="A PicoPocket handheld"> | <img src="assets/PicoPocketRoyale.jpg" height="320" alt="A PicoPocket Royale with the pico-infonesPlus menu on its display"> |
| Photo: [Megazoid](https://github.com/Megazoids-Hut) | Photo: [Gavin Knight](https://github.com/DynaMight1124) |

The [PicoPocket](https://github.com/Megazoids-Hut/PicoPocket) and the [PicoPocket Royale](https://github.com/Megazoids-Hut/PicoPocket-Royale) are handhelds by Megazoid's Hut, built around a Raspberry Pi Pico or Pico 2, with a 320x240 display, a D-pad, four buttons, a speaker and a microSD card slot. The PicoPocket is also described on [Hackster.io](https://www.hackster.io/megazoid/picopocket-cb00f7). Both use the same file, `picopcePlus_PicoPocket_arm.uf2`. This emulator needs an RP2350, so it runs only on the Pico 2 versions of the handhelds.

- **Buttons:** B is button II and A is button I. X (top left) is SELECT and Y (top right) is RUN, so X + Y opens the settings menu.
- **Colors:** the display of the PicoPocket (2 inch) needs its colors inverted, the display of the PicoPocket Royale (2.8 inch) does not. Colors are not inverted by default. If the picture looks like a photographic negative, set **Invert Colors** in the settings menu to ON. The choice is stored in `/lcd.txt` on the SD card and applies to every emulator and to [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader). The file can also be written on a computer: the line `INVERT=1` inverts the colors, `INVERT=0` does not.
- **Screen Mode** offers the same views as on the [Fruit Jam Touch Deck](#fruit-jam-touch-deck): Original, 8:7 and Full width.
- **Sound:** through the speaker, and on the PicoPocket Royale also through the headphone jack. *Volume* in the settings menu, or START + LEFT/RIGHT during a game, sets the level.
- **No PSRAM:** the handhelds play HuCard ROMs, which are copied from the SD card into flash memory before they start. SuperGrafx and CD-ROM² games are not supported.

Support for these handhelds was contributed by Gavin Knight ([DynaMight1124](https://github.com/DynaMight1124)).

***

## CD-ROM² BIOS

CD-ROM² games require a System Card BIOS to boot. The BIOS file must be supplied by the user; it is not distributed with the emulator.

### Placement

- Create a `/bios/` folder in the root of the SD card and place one or more BIOS files there (with a `.pce` extension, or named `cd_bios.rom`).
- Alternatively, place a BIOS file alongside a disc image; this takes precedence over `/bios/` and allows a per-game override.

The emulator identifies BIOS files by CRC32 and, when several are available, selects the most capable variant automatically. For maximum compatibility the **Super CD-ROM System v3.0 (JP)** or the **Arcade Card Pro (JP)** BIOS is recommended.

> [!NOTE]
> Without a recognised BIOS file in `/bios/` (or alongside the disc image), CD-ROM² games will fail to load.

***

## Metadata

The emulator can display box art and a short text description for each ROM when a metadata pack is present on the SD card. With the pack installed, the box art and details of the selected game are shown beside the list, and pressing **START** displays the full description; the screensaver also shows random box art.

A metadata pack can be downloaded from the [releases page](https://github.com/PicoPlus-devel/pico-pcePlus/releases) and extracted to the root of the SD card. It is installed under:

```
/metadata/PCE/
├── images/   (box art, named by ROM CRC32)
└── descr/    (text descriptions, named by ROM CRC32)
```

The pack covers HuCard, SuperGrafx and CD-ROM² games. A CD game (`.cue` or `.chd`) is looked up by its file name: use the title of the game, as in `Lords of Thunder (USA).cue`. Capitals, punctuation and anything between brackets do not matter, and many other spellings and English titles are recognized as well. Titles made for adults have a short description and no box art.

The menu keeps the checksums of the games it has read in `/Metadata/PCE/romcrc.dat` (64.5 KB), so a game is read only once. The file can be deleted at any time; it is then created again.

<img src="assets/screenshots/info.png" width="640" alt="Box art, details and the description of Akumajou Dracula X - Chi no Rondo on the information screen">

***

## Controls

The emulator presents the PC Engine controller mapping on any connected USB controller, NES/SNES controller (directly wired), or Wii Classic Controller (via I²C). Supported USB devices include Sony DualShock 4 / DualSense, Sega Genesis Mini 1 and 2, Retro-bit 8-button Genesis-USB, PlayStation Classic, USB keyboards, and XInput-compatible controllers (Xbox 360, Xbox One, 8BitDo, and similar).

The PC Engine controller has a D-pad, two action buttons (**I** and **II**), and two system buttons (**SELECT** and **RUN**). Button II is on the left and button I on the right, as B and A on a NES controller.

| PC Engine | NES controller | Button Layout NES (default) | Button Layout SNES | Keyboard |
| --- | --- | --- | --- | --- |
| II | B | B | Y | Z |
| I | A | A | B | X |
| SELECT | SELECT | SELECT | SELECT | A |
| RUN | START | START | START | S |

The *Button Layout* setting in the [settings menu](#settings-menu) applies to controllers with four face buttons (SNES, Xbox, PlayStation, Wii Classic), as in pico-infonesPlus. **NES** uses the bottom and the right button; **SNES** the left and the bottom one. The two layout columns name the buttons as on a SNES controller. On an Xbox pad, SNES Y, B and A are X, A and B; on a PlayStation pad Square, Cross and Circle. A Mega Drive pad plays II on A and I on B. The button combinations, such as RUN + I to show or hide the frame rate, always use the NES layout.

During gameplay, **SELECT + RUN** opens the in-game settings menu, from which the game can be quit or reset, save states managed, and settings such as screen mode, framerate overlay and audio output changed. See [Settings menu](#settings-menu) for the full list.

In the file browser, Button2 opens a folder or starts a game, Button1 goes back to the parent folder, START shows metadata and box art, SELECT opens the [settings menu](#settings-menu), and Button3 opens the [recently played list](#recently-played-games). Button3 is X on a SNES or Wii Classic pad, Y on XInput, Triangle on PlayStation and C on Genesis; a plain NES controller has no Button3.

Two-player games are supported. Without a USB controller, the two GPIO controller ports are player 1 and player 2. With a USB controller connected, that pad becomes player 1 and either GPIO port (or a Wii Classic Controller) drives player 2.

***

## Recently played games

The menu keeps a list of the **last 20 games that were started**, most recent first. Open it with **Button3** in the file browser, or with the **Recently played** entry at the top of the [settings menu](#settings-menu). That entry is only present when the settings menu is opened from the file browser, not from inside a running game — which is also the route for pads without a Button3.

In the list:

| Button | Action |
| ------ | ------ |
| UP/DOWN | Select a game. |
| Button2 | Start the highlighted game. |
| Button1 | Close the list and return to the file browser. |
| SELECT | Remove the highlighted game from the list. Asks for confirmation first. This only removes the entry; the file on the SD card is left alone. |
| START | Show [metadata](#metadata) and box art (when available). |

Games are added automatically when they are started, so nothing has to be enabled. HuCard, SuperGrafx and CD games all appear in the list; starting a game that is already in it moves it back to the top. The list closes by itself after a minute without input.

The list is kept in **`/recent_PCE.txt`** in the root of the SD card, as plain text with one game per line. It survives a reboot and can be read, edited or deleted on a PC. Deleting the file simply empties the list, and a damaged file is treated as an empty list — unlike the settings file, nothing else is reset. Each emulator running under [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) keeps its own list.

If a game was moved, renamed or deleted on the SD card in the meantime, the list says so instead of starting it. Use SELECT to remove such an entry.

On boards **without** PSRAM, one entry can be tagged **[READY]**. That is the game whose ROM is currently written to flash, which is the one that starts without waiting for the flashing step. As of v0.4 a ROM that is already in flash is not written again, so restarting that game is immediate.

***

## Graphical menu

![The graphical menu: list of games, game information, settings during a game and splash screen](assets/screenshots/menu.png)

- The list shows the box art and details of the selected game. This requires the [metadata pack](#metadata); without it a QR code with the download link of the pack is shown. With **Box art in list** in the settings menu turned off, the list uses the full width of the screen; START still shows the game information.
- The settings, the screens opened from them and messages open in a panel. During a game, the game remains visible around and through the panel.
- Changed settings are saved when the settings are closed, also when that is done with an entry such as *Quit game*. **UNDO** takes back the changes made since the settings were opened, and **DEFAULT** restores the default values; SELECT goes to these two buttons. A change that restarts the board asks for confirmation first.
- The colors are selected with **Theme** in the settings menu: *Dark*, *Light* or *NES grey*.
- The picture of the splash screen shows a game playing on the television: a title screen and a few seconds of the game, repeated for as long as the splash screen is shown.
- A short tune is played with the splash screen, and the line under the title ends in a firework on its last chord. After that the title changes color. The menu then opens as a circle from the firework. On HDMI and DVI the tune starts 4 seconds after the video signal, because a monitor needs a few seconds before it shows a picture. Any button closes the splash screen and ends the tune. The tune can be turned off with **Startup tune** in the settings menu.
- With **Button clicks** in the settings menu, a short click is heard when a button is pressed in the menu. It is off by default.

***

## Settings menu

The settings menu is opened with SELECT from the file browser, or with SELECT + RUN while a game is
running. Not every entry is available on every board or in every situation. The entries are listed in
the order they appear on screen.

| Setting | Description |
| ------- | ----------- |
| Recently played | Open the list of the [last 20 games that were started](#recently-played-games) and start one of them. File browser only, not available in-game. |
| Quit game | Leave the game and return to the file browser. For CD-ROM² games the Backup RAM (BRAM) is written to the SD card here, and when auto save is enabled a save state is stored as well. In-game only. |
| Reset game | Reset the running game. In-game only. |
| Return to boot loader | Go back to the emulator picker. Only present in [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) builds. |
| Save/Load State | Save or load the game state in one of five slots or the quick save slot, and switch automatic saving on exit and loading on start on or off. In-game only. |
| Screen Mode | Cycle the screen modes: 1:1 or 8:7 pixel aspect ratio, each with or without scanlines. On HSTX boards, games that use a resolution wider than 256 pixels are always shown 1:1. On the [Fruit Jam Touch Deck](#fruit-jam-touch-deck) and the [PicoPocket](#picopocket-and-picopocket-royale) the views Original, 8:7 and Full width are offered instead. |
| Scanline Type | Simple or LCD style scanlines. HSTX boards only. |
| Framerate Overlay | Show the frames per second on screen. On HSTX boards the number of video resyncs is shown next to it. |
| Display Mode | HDMI or DVI output. HSTX boards only. |
| External Audio | Route audio to the I²S/line-out output instead of HDMI. Only on boards with such an output. Selecting DVI as Display Mode enables this automatically, because DVI carries no audio. |
| Theme | Colors of the [graphical menu](#graphical-menu): Dark, Light or NES grey. |
| Box art in list | Show the box art and details of the selected game beside the list. When turned off, the list uses the full width of the screen. On by default. File browser only, not available in-game. |
| Startup tune | Play a short tune with the splash screen. On by default. |
| Button clicks | A short click when a button is pressed in the menu. Off by default. |
| Overscan fix in menu | For TVs that cut off the edges of the picture. **Off** (default), **Rows** leaves the top and bottom text rows of the menus blank, **Rows & columns** also leaves the first and last columns blank. The effect is shown while the setting is changed. It applies to the menus only, not to the game picture. |
| Fruit Jam VU Meter | Let the NeoPixel LEDs follow the audio level. Fruit Jam only. |
| Volume | Volume of the speaker or audio jack (-63 to +23 dB); START + LEFT/RIGHT changes it during a game. A short tune plays while it is selected. Fruit Jam, Feather RP2350 with the TLV320DAC3100, Olimex RP2040-PICO-PC and PicoPocket. |
| Button Layout | The buttons a game uses as II and I. **NES** (default): B and A, the bottom and the right button on a controller with four face buttons. **SNES**: the left and the bottom button: Y and B on a SNES controller, X and A on XInput, Square and Cross on DualShock/DualSense, y and b on a Wii Classic controller. See [Controls](#controls). |
| Overclock | Raise the CPU clock from 252 MHz to 384 MHz. The board reboots to apply the change. Required for SuperGrafx games to run at full speed with audio. HSTX boards only. File browser only, not available in-game. |
| System info | Show the version, the board the program was built for (its name and `HW_CONFIG` number), a QR code that links to this repository, and the available space and size of the SD card, the flash memory, the internal SRAM and, when it is fitted, PSRAM. The available flash memory is the room for a game, whether or not a game is stored there. |
| Controller Test | Show a gamepad graphic that follows the controller a button was last pressed on, plus a list of connected input sources. Useful for checking wiring and button mappings. Hold SELECT + UP for 2 seconds to exit. |
| Enter BOOTSEL Mode | Reboot into BOOTSEL so new firmware can be flashed. |
| USB Drive Mode | Show the SD card on a computer as a USB drive, so games can be added or removed without taking the card out. See [USB drive mode](#usb-drive-mode). File browser only, not available in-game. |
| Reboot | Restart the board. During a game the button must be pressed twice, because progress that has not been saved is lost. Not present when running under pico-bootLoader, where **Return to boot loader** does the same. |

> [!NOTE]
> Changes are saved when the settings are closed. **UNDO** takes them back, **DEFAULT** restores the default values. SELECT goes to these two buttons, see [Graphical menu](#graphical-menu).

***

## USB drive mode

USB drive mode presents the SD card to a computer as a USB mass storage device, so games can be added or
removed without taking the card out of the console. Connect the console to the computer, open the
[settings menu](#settings-menu) with SELECT from the game list and choose **USB Drive Mode**. The card
appears on the computer as a removable drive.

The entry is only offered when the settings menu is opened from the game list. It is not available while
a game is running: the running game holds its save files open and its ROM is mapped out of flash, and
letting the computer rewrite the card underneath that would corrupt both.

When you are finished, eject the drive on the computer. The console notices this and leaves USB drive
mode by itself. Pressing B on the console leaves as well, for when no computer is attached. The game
list is re-read on the way out, so files added from the computer appear without having to restart.

> [!NOTE]
> Transfers are slow. The console is a USB full-speed device and reaches the card a sector at a time
> over SPI, so copying is far slower than reading the card in a card reader. USB drive mode is meant
> for adding or replacing a few games. For filling a card, or for copying a large amount of data, take
> the card out and use a card reader.

Behaviour depends on where controllers are connected on your board.

| Board | Behaviour |
| ----- | --------- |
| Controllers on a separate USB port (boards built with PIO USB, such as the Fruit Jam) | The console's own USB port is free, so controllers keep working and the screen stays on. The menu returns to the game list when you are done. |
| Controllers on the console's own USB port | That port is the one connected to the computer, so a USB controller cannot be used while the card is mounted. Press B on a controller in the NES port, or eject the drive on the computer. The console restarts afterwards. |

On the Fruit Jam with the [Touch Deck](#fruit-jam-touch-deck) (HW_CONFIG 19), the USB-C port is also the serial port for log messages. Entering and leaving USB drive mode disconnects and reconnects the port for about a second, as the drive is added to it and removed again.

***

## Building from source

### Prerequisites

- The [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk), with the `PICO_SDK_PATH` environment variable set.
- CMake 3.13 or later.
- The ARM GCC toolchain (and, for RISC-V builds, the RISC-V toolchain in `$PICO_SDK_PATH/toolchain/RISCV_RPI_2_0_0_2/bin`).
- `picotool` on the `PATH`.

### Clone and build

```bash
git clone --recurse-submodules https://github.com/PicoPlus-devel/pico-pcePlus.git
cd pico-pcePlus
```

Run `./bld.sh -h` to see the available build options for a single configuration, or `./buildAll.sh` to build every supported configuration and collect the resulting UF2 files in the `releases` folder. For the mapping between configuration numbers and specific boards, consult the [pico-infonesPlus](https://github.com/PicoPlus-devel/pico-infonesPlus) documentation.

***

## Flashing

1. Hold the **BOOTSEL** button on the RP2350 board while connecting it to a computer via USB.
2. The board mounts as a USB mass-storage device.
3. Copy the appropriate `.uf2` file to the device.
4. The board reboots automatically and starts the emulator.

***

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.

***

## Credits

### Emulation cores and frameworks

- [pce-go](https://github.com/ducalex/retro-go) — PC Engine / TurboGrafx-16 emulation core, by ducalex (part of retro-go).
- [pico-infonesPlus](https://github.com/PicoPlus-devel/pico-infonesPlus) — shared video, audio, menu, and SD card infrastructure, by Frank Hoedemakers.
- [Mesen2](https://github.com/SourMesen/Mesen2) — used as a reference for the PC Engine CD ADPCM decoder port.

### Video and display

- [PicoDVI](https://github.com/Wren6991/PicoDVI) — DVI output library by Wren6991.
- [pico_lib](https://github.com/shuichitakano/pico_lib) — PicoDVI audio support by [Shuichi Takano](https://github.com/shuichitakano).
- [pico_hdmi](https://github.com/fliperama86/pico_hdmi) — HSTX HDMI/DVI driver with audio by [fliperama86](https://github.com/fliperama86).

### Disc images, storage, and memory

- [libchdr](https://github.com/rtissera/libchdr) — CHD disc-image decompression, with its bundled miniz, LZMA SDK, and zstd dependencies.
- [pico_fatfs](https://github.com/elehobica/pico_fatfs) — FatFs SD card driver by [elehobica](https://github.com/elehobica).
- [PicoPlusPsram](https://github.com/AndrewCapon/PicoPlusPsram) — PSRAM driver by [AndrewCapon](https://github.com/AndrewCapon).
- [lwmem](https://github.com/MaJerle/lwmem) — lightweight memory allocator by [MaJerle](https://github.com/MaJerle).

### Metadata pack

- Box art of the CD-ROM² games from [libretro-thumbnails](https://github.com/libretro-thumbnails); descriptions and details from the [LaunchBox Games Database](https://gamesdb.launchbox-app.com/) and [IGDB](https://www.igdb.com/).
- Names of the games from [Redump](http://redump.org/) and [No-Intro](https://no-intro.org/), by way of [libretro-database](https://github.com/libretro/libretro-database).

### USB and controllers

- [TinyUSB](https://github.com/hathach/tinyusb) — USB host stack.
- [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB) — software USB host implementation on PIO, by [sekigon-gonnoc](https://github.com/sekigon-gonnoc), used to expose a second USB port for controllers.
- [tusb_XInput](https://github.com/Ryzee119/tusb_XInput) — XInput controller driver by [Ryzee119](https://github.com/Ryzee119).
- NES gamepad and Wii Classic Controller support contributed by [PaintYourDragon](https://github.com/PaintYourDragon) and [Adafruit](https://github.com/adafruit).

### Hardware and assets

- PCB design by [John Edgar Park](https://twitter.com/johnedgarpark).
- Additional PCB design and 3D-printable cases (for both PCBs and the WaveShare RP2040/RP2350-PiZero) by [Gavin Knight](https://github.com/DynaMight1124).
- Metadata files provided by [Gavin Knight](https://github.com/DynaMight1124), based on [Ducalex's retro-go-covers](https://github.com/ducalex/retro-go-covers).
- Olimex RP2040-PICO-PC support, including sound through its audio jack, by [DnCraptor](https://github.com/DnCraptor).
- Pico Computer 3 support by [javavi](https://github.com/javavi).
- PCB design for the Waveshare RP2350-PiZero by Liu Szuping ([szuping](https://github.com/szuping)).

### Contributions and assistance

- [Anthropic Claude Opus](https://www.anthropic.com/claude/opus) assisted with the PSG rewrite, the ADPCM decoder port, CHD integration, SuperGrafx work, general bug fixes, the descriptions of some games in the metadata pack, the graphical menu with the picture and the tune of its splash screen, and the documentation.
