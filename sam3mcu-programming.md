Once you have installed the [required software](matrix-creator-quickstart) you can program the SAM3 MCU. The MCU is used to read the sensors.

First, get the firmware.

    wget http://packages.matrix.one/matrix-creator-firmware/firmware-0.8.tar.gz
    tar xzvf firmware-0.8.tar.gz

Then flash the firmware using the [openocd](https://github.com/matrix-io/matrix-creator-openocd) program that should be installed on the Raspberry (with the package matrix-creator-openocd).