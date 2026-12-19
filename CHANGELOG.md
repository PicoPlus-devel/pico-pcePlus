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
- Includes the changes of v0.10_bl (see [HISTORY.md](https://github.com/PicoPlus-devel/pico-pcePlus/blob/main/HISTORY.md)), which so far were only in pico-bootLoader's SD-card archive.

## Fixes

- On boards with HSTX video, in an 8:7 screen mode, games that use a resolution wider than 256 pixels could be shown stretched after a menu had been opened during the game. They are now always shown 1:1.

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
