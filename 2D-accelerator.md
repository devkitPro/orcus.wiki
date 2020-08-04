# Overview

`2D acceleration is supported from Orcus 1.2.0`

The MMSP2 chip within the GP2X has a simple 2D accelerator. It is designed for accelerating the drawing of a Windows CE UI, but the same features can be of use when writing games. It supports two kinds of acceleration: GDI ternary raster operations (blitting and filling); and rotation.

Both are run asynchronously, meaning you can get on with other work on the CPU at the same time. Helper functions are provided to wait for completion if desired.

## Raster operations
The hardware provides a way of accelerating GDI ternary raster operations, which can be used to implement various functions (Orcus provides a few). The [Microsoft GDI documentation](https://docs.microsoft.com/en-us/windows/win32/gdi/ternary-raster-operations) provides full details of how these work, but at a high level, each operation manipulates pixels in the destination graphic by combining the equivalent pixel in the source, destination and pattern (each is optional and can be combined in different ways). In order to use custom raster operations, one has to use the `rgbRasterOp()` function (this is demonstrated in the 2D example), but this page will focus on the helper functions to perform common operations.

## Rotation
The rotation hardware is more limited than that for running raster operations. It can perform a simple graphic copy from one block of memory to another, while also rotating the source image by 0, 90, 180 or 270 degrees. It does not however support transparency of any kind, so one would have to first rotate to an off-screen portion of memory, then use the raster blit if transparency is required.