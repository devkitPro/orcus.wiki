# SD card access
At present, only **reading** files from FAT12/16/32 filesystems is supported. I've tested the code with cards which implement various different versions of the applicable standards, including a 16M MMC, 32M SD (1.x), a 512M SD (2.x), 2G SD (2.x), 16G SDHC and 32G SDXC.

I would strongly recommend you use libfat to access SD cards, but it is possible to access them directly if you wish.

## Using libfat
First, in your Makefile, add `-lfat` to `LIBS` before Orcus. For example:
```makefile
LIBS := -lfat -lorcus
```

Then, in your code, you'll need to add the following:
```c
#include <fat.h>
```

The rest is standard libfat as used with other devkitPro projects. You need to call `fatInitDefault()` before attempting file operations, which will return `true` if the SD card was mounted successfully, or `false` otherwise. If you want to unmount the card (e.g. to allow people to switch to a different card), you'll need to call `fatUnmount("sd")`.