With the following instructions you will be able to run demos for the Everloop LED Array and for the IMU. These demos make use of the [hardware abstraction layer](https://github.com/matrix-io/matrix-creator-hal/tree/master/cpp/driver).

[[https://creator.matrix.one/images/arm-matrix-2.png|alt=MATRIX Creator]]

As a prerequisite, the [FPGA](fpga-programming) and the [SAM3 MCU](sam3mcu-programming) need to be programmed. If you already programmed them, you can skip this step. If you followed the [getting started](getting-started) steps they should have been programmed for you.

You also need to [enable SPI in Raspbian](enable-spi). This is important, it comes disabled by default and without enabling it this demo won't work.

You also need to be able to build C++ programs in the Raspberry Pi. Please install the following programs:

    sudo apt-get install cmake g++ git

Now get the required source code and build it:

    git clone https://github.com/matrix-io/matrix-creator-hal.git
    cd matrix-creator-hal
    mkdir build && cd build
    cmake .. && make

If the project built with no issues you can run the demos. The demos run for ever, you can terminate them with Control+C.

Spinning leds ( [video](https://www.youtube.com/watch?v=0cEtEyCdVI4) ):

    demos/everloop_demo

Arc demo ( [video](https://www.youtube.com/watch?v=1UFFT1JSw4Q) ) :

    demos/arc_demo

IMU demo:

    demos/imu_demo

The IMU demo will print yaw, roll and pitch values to the terminal. For instance:

    yaw = 297.655
    roll = 7.36769
    pitch = 2.79913
    yaw = 297.593
    roll = 7.27593
    pitch = 2.84725

Questions? Post them on [raspberrypi.stackexchange.com](http://raspberrypi.stackexchange.com)! Use the tag #matrix-creator