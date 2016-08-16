# MALOS Hardware Abstraction Layer

MALOS is the program that sits between the low level hardware layer and MATRIX OS. This program allows MATRIX OS to access the board hardware via [ZeroMQ](http://zeromq.org/) sockets.

To use it make sure that you have the most recent version installed:

    apt-get update
    apt-get install matrix-creator-malos

And then run it. You should see an output like the following one:

    $ malos
    **************
    MALOS starting
    **************

    You can query specific driver info using port 20012.
    Registered driver IMU with port 20013.
    Registered driver Humidity with port 20017.
    Registered driver Everloop with port 20021.
