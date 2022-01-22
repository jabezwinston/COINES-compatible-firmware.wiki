Raspberry Pi Pico (RP2040)
--------------------------

- Download `COINES_FW_PICO.uf2`_
- Connect the USB cable of RPi Pico to PC with BOOTSEL button pressed
- Copy `COINES_FW_PICO.uf2`_ to the RPi Pico to the device

Alternately, you can use the following command to flash the firmware

.. code:: bash

    $ picotool load -x COINES_FW_PICO.uf2

NOTE

- You need to have WinUSB driver installed for `picotool` to work in Windows
- Linux user needs to have `udev` rule to use `picotool` without root privileges

.. _COINES_FW_PICO.uf2: https://github.com/jabezwinston/COINES-compatible-firmware/releases/latest/download/COINES_FW_PICO.uf2

Bluepill (STM32F103)
--------------------

- Download `COINES_FW_BLUEPILL.bin`_
- Connect STLink v2/v3 pins (3.3V, GND, SWDIO, SWCLK) to Bluepill board
- Download `STM32CubeProgrammer`_ or `stlink`_ tools
- Flash the firmware

Alternately, you can use the following command to flash the firmware

.. code:: bash

    $ st-flash write COINES_FW_BLUEPILL_no_usb_bootloader.bin 0x8000000

.. _COINES_FW_BLUEPILL.bin: https://github.com/jabezwinston/COINES-compatible-firmware/releases/latest/download/COINES_FW_BLUEPILL_no_usb_bootloader.bin
.. _STM32CubeProgrammer: https://www.st.com/en/development-tools/stm32cubeprog.html
.. _stlink: https://github.com/stlink-org/stlink/releases/latest

Blackpill (STM32F4x1)
---------------------

Blackpill has ROM USB DFU bootloader, hence no extra programmer is needed.

- Download `COINES_FW_BLACKPILL.bin`_
- Download `dfu-util`_ . (Debian/Ubuntu: `sudo apt-get install dfu-util`)
- Hold down BOOT button on the board and press reset button
- Run the below command to flash the firmware

.. code:: bash

    $ dfu-util -a 0 -s 0x08000000:leave -D COINES_FW_BLACKPILL.bin

NOTE

- You need to have WinUSB driver installed for `dfu-util` to work in Windows
- Linux user needs to have `udev` rule to use `dfu-util` without root privileges

  .. code:: bash

        $ cd tools/linux

        $ sudo ./install_udev_rules.sh

.. _COINES_FW_BLACKPILL.bin: https://github.com/jabezwinston/COINES-compatible-firmware/releases/latest/download/COINES_FW_BLACKPILL.bin
.. _dfu-util: http://dfu-util.sourceforge.net/releases/
