# DRAFT

*** Draft ***

You can install [MALOS](https://github.com/matrix-io/matrix-creator-quickstart/wiki/4.-MALOS) from sources. This is useful if you want to change the sources of MALOs or [HAL](https://github.com/matrix-io/matrix-creator-quickstart/wiki/3.-HAL---Everloop-LED-Array-And-IMU).

MALOS depends on HAL, so you need to compile and install HAL first.

Make sure you have the software required for builds.

    sudo apt-get install cmake g++ git

Then, you can proceed with HAL.

    git clone https://github.com/matrix-io/matrix-creator-hal.git
    cd matrix-creator-hal
    mkdir build && cd build
    cmake ..
    make
    sudo make install
