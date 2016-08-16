# MALOS Hardware Abstraction Layer

MALOS is the program that sits between the low level hardware layer and MATRIX OS. This program allows MATRIX OS to access the board hardware via [ZeroMQ](http://zeromq.org/) sockets.

Each device has four sockets.

1. Base port(for instance 20013). ZMQ PULL channel used for device configuration (if configuration is required, most devices set a default value).
2. (base_port + 1) is used as a keepalive channel. ZMQ PULL.
3. (base_port + 2) is used as error channel. ZMQ PUSH.
4. (base_port + 3) is used to send device updates. ZMQ PUSH.

## Install the most recent version

To use it make sure that you have the most recent version installed:

    apt-get update
    apt-get install matrix-creator-malos

## Running malos

And then run it. You should see an output like the following one:

    $ malos
    **************
    MALOS starting
    **************

    You can query specific driver info using port 20012.
    Registered driver IMU with port 20013.
    Registered driver Humidity with port 20017.
    Registered driver Everloop with port 20021.

## Query device list

Once you start 
