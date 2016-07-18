You can build this in your host machine, and then copy the resulting binary to the raspberry pi.

You can install this in the Rasbperry Pi (if you have enough space available) or in your host machine.

    apt-get install gcc-arm-none-eabi
    git clone https://github.com/matrix-io/matrix-creator-mcu
    cd  matrix-creator-mcu/creator && make

Now copy build/ch.bin to the Rasbperry Pi (if you didn't build there) and [flash it](sam3mcu-programming). In order to flash it you need to replace the file blob/ch.bin (or edit the cfg/sam3s.cfg configuration file).

And only then you can flash the SAM3 firmware.

    sudo openocd -f cfg/sam3s.cfg

Questions? Post them on raspberrypi.stackexchange.com! Use the tag #matrix-creator