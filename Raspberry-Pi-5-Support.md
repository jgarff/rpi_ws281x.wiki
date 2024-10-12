# Experimental Raspberry Pi 5 Support
Support for the Raspberry Pi 5 is now available.  Due to significant changes in the Raspberry Pi
hardware, namely the RP1 chipset, a kernel module is now required.  Currently these instructions
are for using GPIO 18.  Other pins and more channels will be added to the driver soon.

There has been significant demand for this feature.  I wanted to get something out as soon as I
could, so not all features (all channels, inverted signal, etc.) are working yet.

Unfortunately I don't have much time to work through hardware setup issues.  It's best to have
a working setup on a prior Raspberry Pi model before attempting to use the Pi5.  The hardware
setup is the same.  This will help us focus on Pi 5 specific issues.  Thanks.

Lastly, this project relates to electricity and electronic hardware.  I take no responsibility
for damage to person, property, Pi, LEDs, or anything else.  You need to know what you're doing.
**As always, use at your own risk.**

![](https://private-user-images.githubusercontent.com/8642203/375915128-9c19cc50-b49c-4f55-86f6-531fd4966ab5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjg3NTg1MjEsIm5iZiI6MTcyODc1ODIyMSwicGF0aCI6Ii84NjQyMjAzLzM3NTkxNTEyOC05YzE5Y2M1MC1iNDljLTRmNTUtODZmNi01MzFmZDQ5NjZhYjUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTAxMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEwMTJUMTgzNzAxWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZjQ0ZmUzNDM3MWMyNDJmNjc5ZDljN2M4ODY2MTQyYzUwNTM2MmUxODQ0YzVkOTAyNjZiZjg1ZWI1MzQ1YmFlZSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.T1dsoeEpPHyT_n9Ry_SC262Kr9fnmvbR70cfgvhXdxM)

## Requirements
* Rasbperry Pi OS 64-bit
* Repository pi5 branch
* Kernel Header Package
* Device Tree Compiler
* Device Tree Overlay
* pinctrl Utility

## Installing Required Components
* Kernel Header Package
  > $ sudo apt install linux-headers
* Device Tree Compiler
  > $ sudo apt install device-tree-compiler
* Pin Control Utility
  > $ sudo apt install raspi-utils

## Building the Kernel Driver
* Check out the pi5 branch
  > $ git checkout pi5
* Go into the rp1_ws281x_pwm subdirectory.
  > $ cd rp1_ws281x_pwm
* Build the kernel module.
  > $ make

## Building the Device Tree Overlay
* Build the device tree overlay
  > $ ./dts.sh

## Loading the Kernel Driver
* Loading the kernel module from the driver directory.
  > $ sudo insmod ./rp1_ws281x_pwm.ko
* Loading the device tree overlay.  This will initialize the device.
  > $ sudo dtoverlay -d . rp1_ws281x_pwm
* Setting up the GPIO (for GPIO 18).
  > $ sudo pinctrl set 18 a3 pn

## Testing
* From the base directory, build the library and test program
  > $ cmake . ; make
* Run the test program
  > $ sudo ./test

