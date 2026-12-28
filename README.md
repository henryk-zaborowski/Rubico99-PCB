# Rubicō99 PCB
NKL (nav-key-less) keyboard PCB with USB-C and JST-SH.

USB-C and JST-SH positons are same as on universal A87/H87 boards.

---
## Images

![Supprted Layouts](images/Rubico99-layout.png)

![PCB Front](images/Rubico99-PCB-front.png)

![PCB Back](images/Rubico99-PCB-back.png)

---
## Key Specs

MCU: STM32F072CBT6

Connectivity: USB-C (breakout) or JST-SH (A87 position)

---
## Firmware (VIAL)

1) Connect PCB via USB-C
2) Press and hold (~5s) reset button to enter bootloader
3) Flash the firmware with QMK Toolbox or `qmk flash`

### [Source code](https://github.com/henryk-zaborowski/vial-qmk/tree/noobensb-rubico99/keyboards/noobensb/rubico99)

---
## KiCAD

Version: 9.0

Plugins:
* [JLC Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit)
* [KiCAD JLCPCB tools](https://github.com/bouni/kicad-jlcpcb-tools)
* [marbastlib MX footprints](https://github.com/ebastler/marbastlib)

---
## Fabrication

Repository includes gerber and other production files needed for fabrication in JLCPCB. (also for assembly)
