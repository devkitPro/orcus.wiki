# How to get started with the ARM940T

The GP2X contains a second CPU, an ARM940T. This is very similar to the main ARM940T core, but with 4k caches instead of 16k, and a PU instead of full MMU. In [gp2x-examples](https://github.com/devkitPro/gp2x-examples), you'll find a `secondcpu` example which demonstrates the use of the second CPU (and an appropriate project layout / `Makefile` for building an o2x).

## Things to consider

The two CPUs run entirely independently of each other, but sit on the same bus. One will be blocked if the other is accessing RAM at the same time, so you'll get the best performance if your code/data fits within their caches. This does not apply if one CPU is trying to access RAM, and the other is accessing an MMSP2 peripheral at the same time, which includes the 32 registers intended for data interchange (exposed in orcus as `arm920data` and `arm940data`) - make use of them if you're passing small data back and forth, or implementing barriers/mutexes/semaphores etc!

### Pointers