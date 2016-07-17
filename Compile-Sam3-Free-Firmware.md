You can build this in your host machine, and then copy the resulting binary to the raspberry pi.

You can install this in the Rasbperry Pi (if you have enough space available) or in your host machine.

    apt-get install gcc-arm-none-eabi
    git clone https://github.com/matrix-io/matrix-creator-mcu
    cd  matrix-creator-mcu/creator && make

Now copy build/ch.bin to the Rasbperry Pi (if you didn't build there) and flash it.