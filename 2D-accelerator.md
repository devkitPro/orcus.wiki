# Overview

* 2D acceleration is supported from Orcus 1.2.0 *

The MMSP2 chip within the GP2X has a simple 2D accelerator. It is designed for accelerating the drawing of a Windows CE UI, but the same features can be of use when writing games. At a high level, it supports two kinds of acceleration: GDI ternary raster operations (blitting and filling); and rotation.

## Raster operations

## Rotation
The rotation hardware is more limited than that for running raster operations. It can perform a simple graphic copy from one block of memory to another, while also rotating the source image by 0, 90, 180 or 270 degrees. It does not however support transparency of any kind, so one would have to first rotate to an off-screen portion of memory, then use the raster blit if transparency is required.