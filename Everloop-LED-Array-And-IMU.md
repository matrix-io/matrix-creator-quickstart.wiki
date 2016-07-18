With the following instructions you will be able to run demos for the Everloop LED Array and for the IMU. These demos make use of the [hardware abstraction layer](https://github.com/matrix-io/matrix-creator-hal/tree/master/cpp/driver).

As a prerequisite, you need to be able to build C++ programs in the Raspberry Pi. Please install the following programs:

    apt-get install cmake
    apt-get install g++
    apt-get install git

Now get the required source code and build it:

    git clone https://github.com/matrix-io/matrix-creator-hal.git
    cd matrix-creator-hal
    mkdir build && cd build
    cmake .. && make


Questions? Post them on [raspberrypi.stackexchange.com](http://raspberrypi.stackexchange.com)! Use the tag #matrix-creator