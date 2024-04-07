Welcome to the tmk_keyboard wiki!

# How to build

## Prepare build environment

Please refer here: https://github.com/tmk/tmk_keyboard/wiki#build-environment

### for Ubuntu user

It seems that avr-gcc package provided by ubuntu has some problem. Please download AVR GCC manually.

1. Download AVR GCC from here: https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers
1. Unzip downloaded file
1. update PATH environment variable

    $ export PATH=/path/to/avr8-gnu-toolchain-linux_x86_64/bin:${PATH}

## Prepare source code

Download and prepare source code

    $ git clone https://github.com/jeongsu816/tmk_keyboard.git
    $ cd tmk_keyboard
    $ git submodule init
    $ git submodule update

## Build ibmpc_usb

    $ cd converter/ibmpc_usb/
    $ make clean -f Makefile.atmega32u4 KEYMAP=han106
    $ make all -f Makefile.atmega32u4 KEYMAP=han106

Makefile.atmega32u4 is for teensy2.0. Please use proper Makefile for other boards