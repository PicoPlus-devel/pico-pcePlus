# CHANGELOG

**v1.0.1** fixes the stutter in Ginga Fukei Densetsu Sapphire, and voices and music that did not stop in CD-ROM² games.

# General Info

Besides HDMI, LCD screens are supported, starting with the Fruit Jam Touch Deck and the PicoPocket handhelds.

[Binaries for each configuration and PCB design are at the end of this page](#downloads___).

[See the hardware section in the readme for how to install and wire up](https://github.com/PicoPlus-devel/pico-pcePlus#hardware-requirements)

> [!IMPORTANT]
> An **RP2350** board is required. The original RP2040 (Pico 1) is not supported.

# v1.0.1

## Fixes

- **Ginga Fukei Densetsu Sapphire no longer stutters.** The game stood still for up to a second each time a new voice started, also with *Overclock* on. It now runs smoothly, and on the Fruit Jam *Overclock* is no longer needed for it.
- **Voices in CD-ROM² games.** A voice that a game stops is now silent at once. Before, it played on to its end, and some games waited for that.
- **Music in CD-ROM² games.** The music now stops when a game loads from the disc, as on a real console. Before, it played on and could stutter, for example on the loading screen of Ginga Fukei Densetsu Sapphire.

# v1.0

## What's new

The menu is now graphical. The buttons work as before.

![The graphical menu: list of games, game information, settings during a game and splash screen](https://github.com/PicoPlus-devel/pico-pcePlus/raw/main/assets/screenshots/menu.png)

- **Game list.** The box art, genre, year, developer, rating and number of players of the selected game are shown beside the list. This needs the [metadata pack](https://github.com/PicoPlus-devel/pico-pcePlus/releases/latest/download/PCEMetadata.zip) on the SD card; without it, a QR code leads to the download. With *Box art in list* turned off in the settings menu, the list uses the full width of the screen.
- **More games in the metadata pack.** The pack now has box art and descriptions for 454 CD-ROM² titles, and for more HuCard games. CD games are recognized by their file name, see [Metadata](https://github.com/PicoPlus-devel/pico-pcePlus/blob/main/README.md#metadata). Download the pack again to get them.
- **Game information.** START shows the box art with the full description, which can now be scrolled.
- **Settings.** The settings are grouped, with switches and sliders. During a game they open over the game, which remains visible behind them. The save states, the recently played games, the controller test, USB drive mode, messages and the progress screen have the same look.
- **Themes.** Choose Dark, Light or NES grey with Theme in the settings menu. This replaces the two settings for the text and background color; colors chosen before are no longer used.
- **Splash screen.** A new splash screen, with a game playing on the television, a short 8-bit tune and a small firework. *Startup tune* in the settings menu turns it off.
- **Button clicks.** The menu can click when a button is pressed. Turn it on with *Button clicks* in the settings menu.
- **No SAVE button.** The menu saves changed settings when the settings are closed. *UNDO* takes the changes back, and *DEFAULT* restores the default values.
- **Reboot and System info.** Two new entries in the settings menu. *System info* shows the version, the board configuration, the available space on the SD card, in flash memory, in SRAM and in PSRAM, and a QR code with the link to GitHub.

See [Graphical menu](https://github.com/PicoPlus-devel/pico-pcePlus/blob/main/README.md#graphical-menu).

## Fixes

- **Xbox One and Xbox 360 controllers.** The menu showed the names of the A and B buttons the wrong way round.
- **Crashes.** Large sprites at the left edge of the screen could overwrite other data. This made the emulator crash, for example when opening the settings menu during a game.
- **Sound in CD-ROM² games.** The music no longer pops and crackles, and voices sound smoother.
- **Save states of CD-ROM² games.** After loading a state, the music continues where the state was saved.
- **CD-ROM² games.** Saving the settings while CD music was playing could disturb the reading of the disc or damage a file.
- **Empty file list.** After quitting a CD-ROM² game, the file list was sometimes empty until the board was restarted.
- **Quit game, Reset game and Save/Load State** in the settings menu no longer react to LEFT and RIGHT, only to the play button.
- The message for a game that does not fit in flash memory showed wrong numbers.
- PicoPocket: the speaker no longer pops when sound starts and stops.
- PicoPocket: the controller test in the settings menu shows the built-in buttons, and SELECT + UP leaves it. Before, it did not react and the board had to be switched off.
- PicoPocket with a Pico 2: the sound no longer drops out for a moment every few seconds.
- RP2350 boards: the sound of a WAV file played in the menu no longer has a very short gap every six seconds.
- The screen saver never showed about one in sixteen of the box art pictures.
- After games had been removed from the SD card, the game list sometimes showed unreadable characters.
- When the board was reset while it read the SD card, the card was sometimes not found until the next reset.

# previous changes

See [HISTORY.md](https://github.com/PicoPlus-devel/pico-pcePlus/blob/main/HISTORY.md)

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
