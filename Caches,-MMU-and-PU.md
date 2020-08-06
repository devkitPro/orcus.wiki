# Introduction
Not strictly a GP2X feature, but nevertheless Orcus includes some utility functions to help using the CPU caches, MMU (**ARM920T only**) and PU (**ARM940T only**).

| CPU | Data cache | Instruction cache | Memory unit |
| - | - | - | - |
| ARM920T | 16K | 16K | MMU |
| ARM940T | 4K | 4K | PU |

This page is not intended to be a complete guide, to understand how the caches, MMU and PU work, and how they interact with one another, you should read the official ARM documentation:
* [ARM920T](https://developer.arm.com/documentation/ddi0151/c/memory-management-unit?lang=en)
* [ARM940T](https://developer.arm.com/documentation/ddi0092/b/protection-unit?lang=en)

## MMU

## PU