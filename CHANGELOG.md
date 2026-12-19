# CHANGELOG

**v0.11** adds support for the Adafruit Fruit Jam Touch Deck and the PicoPocket handhelds and a *Button Layout* setting, extends the volume setting to more boards, lets USB controllers recover by themselves when they briefly stop responding, and fixes wide games that could be shown stretched in an 8:7 screen mode.

# General Info

Besides HDMI, LCD screens are supported, starting with the Fruit Jam Touch Deck and the PicoPocket handhelds.

[Binaries for each configuration and PCB design are at the end of this page](#downloads___).

[See the hardware section in the readme for how to install and wire up](https://github.com/PicoPlus-devel/pico-pcePlus#hardware-requirements)

> [!IMPORTANT]
> An **RP2350** board is required. The original RP2040 (Pico 1) is not supported.

# v0.11

## What's new

- **Adafruit Fruit Jam Touch Deck.** The emulator now runs on an Adafruit Fruit Jam with the [Fruit Jam Touch Deck 2.8"](https://www.adafruit.com/product/6562) display instead of a monitor. Screen Mode offers three views: the original size, 8:7 and full width. SuperGrafx and CD-ROM² games are supported. Sound comes from the speaker or the headphone jack of the Fruit Jam. See [Fruit Jam Touch Deck](https://github.com/PicoPlus-devel/pico-pcePlus#fruit-jam-touch-deck).
- **PicoPocket and PicoPocket Royale.** The emulator now runs on these handhelds (Raspberry Pi Pico 2 versions), using their own display, buttons and speaker. If the colors look wrong, switch on Invert Colors in the settings menu. See [PicoPocket and PicoPocket Royale](https://github.com/PicoPlus-devel/pico-pcePlus/blob/main/README.md#picopocket-and-picopocket-royale).
- **USB controllers.** A USB controller that briefly stopped responding stayed unresponsive until it was plugged in again. It now recovers by itself.
- **Button layout.** The new *Button Layout* setting, as in pico-infonesPlus, chooses the buttons for II and I on controllers with four face buttons. NES, the default, uses the bottom and the right button, as before. SNES uses Y and B. A SNES controller on the GPIO port now follows the setting as well; with NES it uses B and A, like a USB controller.
- **Volume.** *Fruit Jam Volume Control* in the settings menu is now called *Volume* and also sets the level of the PicoPocket handhelds, the Feather RP2350 with the TLV320DAC3100 and the audio jack of the Olimex RP2040-PICO-PC. A short tune plays while it is selected, so you can hear the level. START + LEFT/RIGHT changes it during a game, as on the Fruit Jam.

## Fixes

- On boards with HSTX video, in an 8:7 screen mode, games that use a resolution wider than 256 pixels could be shown stretched after a menu had been opened during the game. They are now always shown 1:1.

# v0.10_bl

This version is built for [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) only, and is included in its SD-card archive. It has no release of its own: without pico-bootLoader, keep using v0.10.

## What's new

- **Attract mode.** pico-bootLoader's new attract mode can now start the emulator with a random game from `/roms/PCE`. CD games take part too when a System Card BIOS is on the card: attract mode presses RUN on the BIOS screen. Press any button to play that game yourself.

## Changes

- Built with Pico SDK 2.3.1. This leaves a little more memory free, about 0.4 KB.
- On boards with HSTX video and no PSRAM, a progress bar is now shown while a game is written to flash, instead of a blank screen.

# v0.10

## What's new

- **Pico Computer 3.** The emulator now runs on the [Pico Computer 3](https://github.com/UKTailwind/Pico-Computer-3): HDMI, sound through HDMI or the audio jack, USB controllers, PSRAM, and NES or SNES controllers and a Wii Classic controller on the I/O header. The pin assignment may still change. See [Pico Computer 3](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3) in the pico-infonesPlus readme. Thanks to javavi.
- **PCB for the Waveshare RP2350-PiZero.** The emulator now runs on a PCB for the Waveshare RP2350-PiZero, designed by szuping: HDMI, sound through HDMI or the audio jack, a USB controller on the PIO-USB port, NES and SNES controller ports, and a socket for an ESP32 module that connects Bluetooth controllers through [BlueRetro](https://github.com/darthcloud/blueretro). The PCB design is not yet available. See [PCB with Waveshare RP2350-PiZero](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero) in the pico-infonesPlus readme. **Known issue:** on this board, with *Overclock* on, some TVs and monitors lose the picture for a few seconds at a time during CD-ROM² games; others show it without interruption. This is a limitation of the RP2350-PiZero at 384 MHz. At the default 252 MHz, and with HuCard games, this does not occur.

## Changes

- **NES and SNES controllers on the controller ports are now read with the same timing as a real console**, on all boards. Thanks to javavi.
- Under pico-bootLoader, the settings menu entry that goes back to the bootloader is now called **Return to boot loader**.
- **Pico Computer 3** (updated 15 November 2026): the NES and SNES controllers on the I/O header moved to other pins. See [Pico Computer 3](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3) in the pico-infonesPlus readme for the new pins, and download `picopcePlus_PicoComputer3_arm.uf2` again.

## Fixes

- **The picture no longer drops out in DVI mode.** On boards with HSTX video, with *Display Mode* set to DVI, the picture could randomly drop out, most often in CD games.
- **No more flickering lines in DVI mode.** On boards with HSTX video, with *Display Mode* set to DVI, now and then a single line was shown shifted to the right for one frame.

# v0.9

## Changes

- **The Video Clock Fix setting has been removed.** It is no longer needed, see below. On a board where it was turned on, a USB controller on the built-in USB port works again.
- **Overclock** now raises the CPU clock to 384 MHz instead of 378 MHz.
- **SuperGrafx games on boards without PIO-USB.** On boards with HSTX video and PSRAM whose only USB port is the board's own, such as a Pimoroni Pico Plus 2 with the Adafruit DVI breakout, selecting a SuperGrafx game in the file browser now switches the board to 384 MHz, as on the Adafruit Fruit Jam. These games then run at full speed with sound. The board restarts to switch.
- **USB keyboard in the menus.** Enter selects and Esc goes back.

## Fixes

- **No more dots or lines in the picture with Overclock on.** On boards with HSTX video, some TVs and monitors showed small dots or short dotted lines, for example on dark screens, while Overclock was on. The picture is now clean, and the built-in USB port can still be used for controllers and USB drive mode. Thanks to szuping for the hint that led to this fix.
- **USB controllers on the Adafruit Fruit Jam and other boards with PIO-USB are now found at every start.** On boards with an older RP2350 chip they were often not detected.

# v0.8.1

## What's new

- **PicoNES PCB with SNES controller ports.** PCB design v2.8, designed by John Edgar Park ([johnedgarpark](https://twitter.com/johnedgarpark)), has two SNES controller ports, so original SNES controllers plug in without an adapter cable. The Gerber file `pico_nesPCB_v2.8_SNES_PORTS.zip` is attached below. See [Custom PCBs](https://github.com/PicoPlus-devel/pico-pcePlus#picones-pcb) in the readme.
- All PCB designs, with parts lists and pictures, are now described in the [PCB README](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md).

The binaries are the same as in v0.8.

# v0.8

After updating, all settings return to their defaults once. Saves and save states on the SD card are untouched.

## What's new

- ~~**New setting: Video Clock Fix** (boards with HSTX video whose only USB port is the board's own, such as the Pimoroni Pico Plus 2, the Adafruit Metro RP2350 and the Murmulator M2). Turn it on if your TV or monitor shows small dots or lines in the picture with Overclock on. A USB controller can then no longer be used; use a NES, SNES or Wii controller instead.~~ Removed in v0.9.
- **Olimex RP2040-PICO-PC.** The emulator now runs on the [Olimex RP2040-PICO-PC](https://www.olimex.com/Products/MicroPython/PICO/RP2040-PICO-PC/) with a Raspberry Pi Pico 2: HDMI, sound through HDMI and the audio jack, a USB controller on the USB-A port and a NES or SNES controller on the UEXT connector. See [Olimex RP2040-PICO-PC](https://github.com/PicoPlus-devel/pico-infonesPlus#olimex-rp2040-pico-pc) in the pico-infonesPlus readme. Contributed by [DnCraptor](https://github.com/DnCraptor).

## Fixes

- **The Overclock setting always matches the speed the board runs at.** It could show on while the board ran at the normal speed, or off while the board was still overclocked.
- **The Controller Test screen is now closed by holding SELECT + UP** for 2 seconds. SELECT + START conflicted with some 8BitDo wireless controllers.
- **The B button of the AliExpress SNES USB controller works without pressing Y first.**

# v0.7

Upgrading is only a matter of flashing the new `.uf2` — your settings, saves and save states on the SD card are untouched.

## What's new

- **Overscan fix in menu.** A new setting for TVs that cut off the edges of the screen. It leaves the top and bottom rows of the menus blank, and optionally the first and last columns as well. The change is shown right away in the settings menu.
- **More options on one page in the settings menu.** The color palette is now only shown while one of the menu color options is selected, which leaves room for more options on screen.
- **Quicker saving in the settings menu.** Press SELECT on any setting to jump straight to the SAVE/CANCEL/DEFAULT row.

## Fixes

- **Controller test screen** shows the controller outline and the list of controllers correctly again.

# v0.6

Upgrading is only a matter of flashing the new `.uf2` — your settings, saves and existing save states on the SD card are untouched.

## New

- **USB drive mode.** The SD card can be shown on a PC over USB, so ROMs and save
  data can be copied without taking the card out of the console. It is started
  from the **USB drive mode** entry in the settings menu, which appears only when
  that menu is opened from the rom browser, not during a game. Eject the drive on
  the computer when finished, or press Button2 on the console.
  - On some boards a USB game controller uses the very port the cable to your
    computer needs, so only one of the two can be plugged in at a time. On
    those the menu is operated with a controller on a NES/SNES port or a Wii
    Classic controller. Boards with a separate controller port are unaffected.
  - On boards that draw the screen directly (PicoDVI configurations such as the
    Waveshare RP2350 PiZero) the picture cannot be kept alive at the same time,
    so the screen goes black until you are done and the console restarts
    afterwards. A warning screen explains this before anything happens.
  - See [USB drive mode](https://github.com/PicoPlus-devel/pico-pcePlus#usb-drive-mode).

## Fixes

- **Save states for CD games can be reloaded after restarting a game.** Previously
  a CD save state could only be restored within the same session; after leaving the
  game and starting it again it produced corrupted graphics. State files for CD
  games are about 400 KB larger as a result. Existing save states still load.
- **Save states for SuperGrafx games** now include the second video chip's memory,
  which was previously left out.
- **Steadier PSRAM start-up.** A step in the memory initialisation could finish
  early and leave the interface out of step, which made start-up unreliable on
  some boards.
- **Overclocking is held to a slightly higher minimum voltage,** which reduces the
  chance of small screen artefacts in the menu.

## Known issues

- **Ginga Fukei Densetsu Sapphire stutters during gameplay.** The picture updates at
  roughly half rate in busy scenes. The cause is understood — the emulator needs
  more time per frame than one frame allows — but there is no fix at present. Other
  CD games are unaffected. See
  [issue #17](https://github.com/PicoPlus-devel/pico-pcePlus/issues/17).

# v0.5

A maintenance release. It brings the shared menu and support code up to date; the emulator itself is unchanged. Upgrading is only a matter of flashing the new `.uf2` — your settings, saves and save states on the SD card are untouched.

## Fixes

- **DVI-only monitors show a picture again.** With **Display Mode** set to DVI, some older screens that accept DVI but not HDMI stayed black. They work again.
- **Steadier start-up.** The board lets its power settle before switching to the higher clock speed.

# v0.4

## New

- **Recently played list.** The last 20 games that were started are kept, newest first. It is opened with Button3 in the rom browser, or with the **Recently played** entry at the top of the settings menu. That entry is present only when the settings menu is opened from the rom browser, which is also the route for pads without a Button3.
	- Button2 starts the selected game, SELECT removes it from the list, START shows its artwork, Button1 closes the list.
	- HuCard, SuperGrafx and CD games are all listed.
	- The list is plain text in `/recent_PCE.txt` in the root of the SD card. A game that is no longer present is reported as missing when it is started. An unreadable list is treated as empty; no other settings are affected.
	- See [Recently played games](https://github.com/PicoPlus-devel/pico-pcePlus#recently-played-games).
- **Roms already present in flash are no longer re-flashed** (boards without PSRAM), so restarting the last played game no longer waits for the flashing step. The image is verified before the write is skipped. That game is marked `[READY]` in the recently played list.
- **SNES controllers on the GPIO controller port**: all 12 buttons are read. In the menu A chooses, B goes back and X opens the recently played list. Previously a SNES pad was read as a NES pad and these buttons were mapped incorrectly. NES pads are unaffected.
- **PicoNES PCB design v2.6** replaces v2.1 in the release assets: through-holes for mounting a Pico 2, Pico 2 W or Pimoroni Pico Plus 2 on male headers, and corrected D3/D4 silkscreen labels on controller port 2. No firmware change is required for either revision. See [Custom PCBs](https://github.com/PicoPlus-devel/pico-pcePlus#custom-pcbs).

## Fixes

- Controller Test reports the detected pad type, names the buttons accordingly and shows the raw word sent by a pad on the GPIO port. Buttons of a NES pad were previously labelled in SNES order.
- Reset to defaults no longer carries over the obsolete standalone scanline flag from the loaded settings file.

# v0.3

- **Overclock on/off toggle** in the settings menu (HSTX boards only). The menu will reboot after the change is saved. Some HuCard games run better with a higher overclock.
- The in-game settings menu now scrolls when there are more entries than fit on screen.

## Fixes

- Small splash-screen fix.


# v0.2

## New

- You can now play audio CDs with the CD player built into the System Card BIOS. Put a `.cue`/`.bin` or `.chd` image of a music CD on the SD card and start it like a CD game: the track list appears and playback, track skip, pause and the level meters all work.

## Fixes

- Davis Cup Tennis no longer goes to a black screen after the match starts.
- Battle Royale no longer crashes shortly after startup.
- Cadash: in-game dialog boxes now render correctly. Some flicker on the dialog screen remains; see [#9](https://github.com/PicoPlus-devel/pico-pcePlus/issues/9).
- SuperGrafx graphics fixes in:
	- Ghouls 'n Ghosts
	- Aldynes
	- Darius Plus
	- Madou King Granzort
- Fixed screen tearing in CHD-based CD games.
- Reduced audio crackle in CD games on some board configurations. See [#11](https://github.com/PicoPlus-devel/pico-pcePlus/issues/11).
- Game speed now matches the real PC Engine refresh rate (59.826 Hz). Previously the emulator ran slightly too fast, which made some titles play noticeably quicker than on original hardware.
- The FPS overlay now reports a one-second running average instead of a noisy per-frame value.

## For developers

- Added a Linux host test harness (`hosttest/`) that runs the emulator core on a PC for faster debugging — no Pico or flashing needed. See `hosttest/README.md`.
- The host test harness now accepts arbitrary controller input via the new `PCE_PRESS_KEYS=<frame>:<hexmask>[,…]` env var, in addition to the existing `PCE_PRESS_RUN` and `PCE_HOLD_FIRE`.
- The host test harness can now load CD games (CUE/BIN and CHD), not just HuCard ROMs.
- New `PCE_QUIRK` env var on the host test harness lets you force per-game compatibility quirks on or off when reproducing issues.


# v0.1

First public release. There will be bugs. Please register an issue when you encounter one.

## Features

**HuCard / TurboGrafx-16**

- Standard PC Engine / TurboGrafx-16 cartridge ROMs (`.pce`) are loaded directly from the SD card.

**SuperGrafx (.sgx)**

- SuperGrafx titles are recognised and dispatched to the second VDC.
- Requires an RP2350 board with PSRAM.
- VPC sprite-priority modes 1 and 2 are implemented, with VDC1/VDC2 sprite layering and VDC2 scroll synchronization. Per-scanline background scroll-Y follows Mesen2's IncScrollY model so vertical parallax tracks correctly through the frame.
- Still under development: some titles exhibit residual graphical glitches (for example per-frame platform flicker in Ghouls 'n Ghosts).
- On HSTX-based boards the CPU is overclocked to 378 MHz to sustain 60 fps. At this clock the TinyUSB host stack is disabled; USB controllers continue to work through Pico-PIO-USB.
- On PicoDVI-based boards the CPU remains at 252 MHz; SuperGrafx titles fall back to frameskip and audio is does not work.

Most .sgx games still have graphical glitches. This game has severe graphical glitches:

- Madou King Granzort (Japan)

**CD-ROM² / Super CD-ROM²**

- CD-ROM² and Super CD-ROM² games are supported.
- Two disc-image formats accepted:
	- **CUE/BIN** — uncompressed (recommended).
	- **CHD** — MAME's compressed disc-image format, decompressed sector-by-sector at run time. Generally slower than CUE/BIN; useful when SD card space is limited.
- CD-DA audio playback and ADPCM streaming.
- Requires an RP2350 board with PSRAM and a user-supplied System Card BIOS at `/bios/` (or alongside the disc image). 
- BIOS files must use the `.pce` extension or be named `cd_bios.rom`. They are identified by CRC32, and when several are present the most capable variant is selected automatically. For broadest compatibility, **Super CD-ROM System v3.0 (JP)** or **Arcade Card Pro (JP)** is recommended.
- CD playback (most notably CHD) is sensitive to SD card speed. Slow or aging cards can cause intermittent horizontal black-line flicker; a faster card resolves it.

**Save states**

- Manual save and load slots through the in-game menu.
- Optional auto-save mode stores a state when the game exits and offers to resume it the next time the same ROM is launched.
- State files are stored on the SD card under `/savestates/PCE/<CRC32>/`.
- SuperGrafx state is preserved: VDC2 registers, VRAM2, SPRAM2, VPC, and extended WRAM are appended to the state file alongside the VDC1 block.

**Backup RAM (BRAM)**

- CD-ROM² games that use the System Card's BRAM (for in-game save data) have it persisted automatically alongside the save states.

**Audio**

- PSG emulation reworked against the Mesen2 reference model; addresses previously missing sound effects.
- Per-scanline audio generation.
- Optional I²S external audio output (PCM5000A / TLV320DAC3100).
- Audio recording on PSRAM boards.

**Display**

- HDMI output via HSTX (RP2350) and PicoDVI drivers.
- 8:7 and 1:1 screen modes, scanline effects, FPS overlay, VU meter.

**Controllers**

- USB controllers including Sony DualShock 4 / DualSense, 8BitDo, XInput (Xbox 360 / One), Sega Genesis Mini 1 and 2, Retro-bit 8-button Genesis-USB, PlayStation Classic, and USB keyboards.
- Directly wired NES / SNES gamepads.
- Wii Classic Controller over I²C.

**Metadata**

- Box art and short text descriptions are displayed in the file browser when a metadata pack is installed under `/metadata/PCE/`. The screensaver shows random box art.

## Use of AI

The PSG rewrite, ADPCM decoder port, CHD integration, SuperGrafx work, and general bug fixes were developed with the help of [Anthropic Claude (Opus 4.6 and 4.7)](https://www.anthropic.com/claude/opus).


<a name="downloads___"></a>
## Downloads by configuration

Binaries for each configuration are listed below. Only RP2350-based boards are supported; no RP2040 / Pico 1 binaries are provided.

For board-by-board wiring, supported display modes, and which UF2 file to flash, refer to the [pico-infonesPlus documentation](https://github.com/PicoPlus-devel/pico-infonesPlus#setup). The set of supported boards and their pinouts is identical between the two projects.

### Standalone boards

| Board | Binary |
|:--|:--|
| Adafruit Metro RP2350 | [picopcePlus_AdafruitMetroRP2350_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitMetroRP2350_arm.uf2) |
| Adafruit Fruit Jam | [picopcePlus_AdafruitFruitJam_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitFruitJam_arm_piousb.uf2) |
| Adafruit Fruit Jam with the Fruit Jam Touch Deck | [picopcePlus_AdafruitFruitJamTouchDeck_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitFruitJamTouchDeck_arm_piousb.uf2) |
| PicoPocket and PicoPocket Royale | [picopcePlus_PicoPocket_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_PicoPocket_arm.uf2) |
| Adafruit Feather RP2350 with TLV320DAC3100 | [picopcePlus_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2) |
| Waveshare RP2350-PiZero | [picopcePlus_WaveShareRP2350PiZero_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_WaveShareRP2350PiZero_arm_piousb.uf2) |

### Breadboard

| Board | Binary |
|:--|:--|
| Pico 2 | [picopcePlus_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitDVISD_pico2_arm.uf2) |
| Pimoroni Pico Plus 2 | [picopcePlus_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitDVISD_pico2_arm.uf2) |

### PicoNES PCB (PCB required)

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picopcePlus_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitDVISD_pico2_arm.uf2) |
| Pimoroni Pico Plus 2 | [picopcePlus_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_AdafruitDVISD_pico2_arm.uf2) |

PCB with NES controller ports: [pico_nesPCB_v2.6.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/pico_nesPCB_v2.6.zip). [Readme](https://github.com/PicoPlus-devel/pico-pcePlus#picones-pcb)

PCB with SNES controller ports: [pico_nesPCB_v2.8_SNES_PORTS.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/pico_nesPCB_v2.8_SNES_PORTS.zip). [Readme](https://github.com/PicoPlus-devel/pico-pcePlus#picones-pcb)

3D-printed case for v2.6 (it does not fit v2.8): [thingiverse.com/thing:6689537](https://www.thingiverse.com/thing:6689537). When the board is fitted on male headers, use the latest top cover; the older covers assume a Pico soldered flat and leave no room for the USB cable.

### PicoNES Mini PCB, Waveshare RP2350-Zero (PCB required)

| Board | Binary |
|:--|:--|
| Waveshare RP2350-Zero | [picopcePlus_WaveShareRP2350ZeroWithPCB_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_WaveShareRP2350ZeroWithPCB_arm.uf2) |

PCB: [Gerber_PicoNES_Mini_PCB_v2.0.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/Gerber_PicoNES_Mini_PCB_v2.0.zip). [Readme](https://github.com/PicoPlus-devel/pico-pcePlus#picones-mini-pcb)

3D-printed case: [thingiverse.com/thing:7041536](https://www.thingiverse.com/thing:7041536)

### PicoNES Micro PCB, Waveshare RP2350-USBA (PCB required)

[Binary](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_WaveShare2350USBA_arm_piousb.uf2)

PCB: [Gerber_PicoNES_Micro_v1.2.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/Gerber_PicoNES_Micro_v1.2.zip). [Readme](https://github.com/PicoPlus-devel/pico-pcePlus#picones-micro-pcb)

[Build guide](https://www.instructables.com/PicoNES-RaspberryPi-Pico-Based-NES-Emulator/)

### Pimoroni Pico DV

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picopcePlus_PimoroniDVI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_PimoroniDVI_pico2_arm.uf2) |
| Pimoroni Pico Plus 2 | [picopcePlus_PimoroniDVI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_PimoroniDVI_pico2_arm.uf2) |

### SpotPear HDMI

For more info about the SpotPear HDMI see https://spotpear.com/index/product/detail/id/1207.html and https://spotpear.com/index/study/detail/id/971.html.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picopcePlus_SpotpearHDMI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_SpotpearHDMI_pico2_arm.uf2) |

### Murmulator M1

For more info about the Murmulator see https://murmulator.ru/.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picopcePlus_MurmulatorM1_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_MurmulatorM1_pico2_arm.uf2) |

### Murmulator M2

For more info about the Murmulator see https://murmulator.ru/.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picopcePlus_MurmulatorM2_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_MurmulatorM2_arm.uf2) |

### Olimex RP2040-PICO-PC

| Board | Binary |
|:--|:--|
| Pico 2 | [picopcePlus_OlimexPicoPC_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_OlimexPicoPC_arm.uf2) |

There is no Pico 2 W binary for this board.

### Pico Computer 3

For more info about the Pico Computer 3 see https://github.com/UKTailwind/Pico-Computer-3

| Board | Binary |
|:--|:--|
| Pico Computer 3 (PC3) | [picopcePlus_PicoComputer3_arm.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_PicoComputer3_arm.uf2) |

### PCB Waveshare RP2350-PiZero

For more info about this PCB, designed by Liu Szuping, see [PCB with Waveshare RP2350-PiZero](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero). The PCB design is not yet available.

| Board | Binary |
|:--|:--|
| Waveshare RP2350-PiZero (*) | [picopcePlus_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/picopcePlus_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2) |

This binary is only for the RP2350-PiZero on this PCB.

(*) If you fitted this board with PSRAM and it has a non-Winbond flash chip, apply the [flash_config fix](https://github.com/PicoPlus-devel/pico-infonesPlus#psram-with-a-non-winbond-flash-chip) before flashing the emulator.

### Other downloads

- Metadata: [PCEMetadata.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/PCEMetadata.zip)

Extract the zip file to the root folder of the SD card. Select a game in the menu and press START to show more information and box art. Works for most official released games. The screensaver shows floating random cover art.

- PCB Gerber files. Upload the zip file unchanged to a PCB manufacturer. See the [PCB README](https://github.com/PicoPlus-devel/pico_shared/blob/main/PCB/README.md) for parts lists and build instructions.
  - PicoNES v2.6, NES controller ports: [pico_nesPCB_v2.6.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/pico_nesPCB_v2.6.zip)
  - PicoNES v2.8, SNES controller ports: [pico_nesPCB_v2.8_SNES_PORTS.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/pico_nesPCB_v2.8_SNES_PORTS.zip)
  - PicoNES Mini (Waveshare RP2350-Zero): [Gerber_PicoNES_Mini_PCB_v2.0.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/Gerber_PicoNES_Mini_PCB_v2.0.zip)
  - PicoNES Micro (Waveshare RP2350-USB-A): [Gerber_PicoNES_Micro_v1.2.zip](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/Gerber_PicoNES_Micro_v1.2.zip)
