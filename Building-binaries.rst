- Clone the repository

  .. code:: bash

        $ git clone https://github.com/jabezwinston/COINES-compatible-firmware

        $ cd COINES-compatible-firmware

        $ git submodule update --init
    
- Install dependencies ( Debian based systems like Ubuntu )

  .. code:: bash

      $ sudo apt-get install gcc make

- Get `GNU Arm Embedded Toolchain`_, extract and add to environmental variable PATH.

- Test if the toolchain is found. Use `which` for Linux and `where` for Windows.

    .. code:: bash

      $ which arm-none-eabi-gcc

      C:\> where arm-none-eabi-gcc

- Build the binaries

  - For RPi Pico board (RP2040)

    .. code:: bash

          $ make BOARD=PICO

  - For Bluepill board (STM32F103C8T6)

    .. code:: bash

      $ make BOARD=BLUEPILL

  - For Blackpill board (STM32F4x1CCU6)

    .. code:: bash

      $ make BOARD=BLACKPILL

.. _GNU Arm Embedded Toolchain: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm

.. role:: bash(code)
   :language: bash