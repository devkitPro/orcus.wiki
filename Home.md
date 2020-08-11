# Orcus - a bare metal library for GP2X development

Orcus is a bare metal library for GP2X development, intended for use on top of devkitARM. For instructions on setting up a development environment, take a look at the [devkitPro pacman documentation](https://devkitpro.org/wiki/devkitPro_pacman). You'll find Orcus included in the gp2x-dev group, along with gp2x-examples showing how to use the various features. You can also follow the [[Getting Started]] guide.

It works on both F100 and F200 transparently (i.e. you do not need to release separate binaries as used to be common practice), but does not support later Pollux-based hardware (i.e. F300, Wiz, Caanoo).

## Current features
* [[Buttons]] (and joystick)
* [[RGB layers]]
* [[ARM940T]]
* Audio
* [[SD card|SD]] (read-only at present)
* UART (by default set up as 11520 8N1 serial console)
* NAND (useful for firmware development, like the [Open2x bootloader](https://github.com/Orkie/open2x-bootloader))
* [[Hardware timer|Hardware Timer]]
* [[DMA]] copying
* [[2D accelerator]] (blit, rotate, pattern fill)
* [[Controlling CPU speed|CPU clock]]
* [[Caches, MMU and PU]]

## Not yet supported
* I2C (read serial number)
* YUV layers
* F200 touchscreen
* Interrupts

# Documentation
API reference: [https://www.gp2x.dev/orcus](https://www.gp2x.dev/orcus)

Examples: [https://github.com/devkitPro/gp2x-examples](https://github.com/devkitPro/gp2x-examples)