TODO: Replace references to "https://github.com/arhuaco/" once we move the code to the official repo.

MALOS-eye is a component that exposes computer vision capabilities. At the moment it can be used by MATRIX-OS (or other programs) to get demographics data.

This document is work in progress. It shows how to install MALOS-eye from scratch, starting from a Raspbian image. If you already did the [Getting started](2.-Getting-Started) instructions and you are experienced with Linux you might need to adjust some of the instructions.

First, let's initialize the system adding the package repository.

    echo "deb http://packages.matrix.one/matrix-creator/ ./" | sudo tee --append /etc/apt/sources.list

Now let's update the packages.

    sudo apt-get update
    sudo apt-get upgrade

Now enable the camera and reboot (You can debug from raspi-config or with "sudo reboot").
 
    sudo raspi-config

You need to reboot for the camera to be enabled because the Linux kernel was updated and we need to use the new kernel with a new module.

Now install required packages.

    sudo apt-get install malos-eye git libzmq3-dev

Log in again. You can run MALOS-eye in a console session.

    malos_eye 
    **************
    MALOS eye starting
    **************
    
    You can query specific driver info using port 22012.
    Registered driver GESTURE with port 22013.

Now let's get the Javascript sample code that talks to MALOS-eye.

    cd && mkdir git && cd git
    git clone https://github.com/arhuaco/malos-eye.git && cd malos-eye
    git submodule init && git submodule update

You need to install Node.js for the Raspberry. There are instructions for this in the [MALOS](4.-MALOS) wiki page.

Then you need to get into the directory malos-eye/examples and install the required Node.js modules.

    npm install zmq protobufjs

Ready to talk to MALOS-eye! First, let's find out about the MALOS process. It has a single driver for the moment.

    node test_driver_info.js 
    { info: 
       [ { driver_name: 'GESTURE',
           base_port: 22013,
           provides_updates: true,
           delay_between_updates: 1000,
           needs_pings: true,
           timeout_after_last_ping: 5000,
           notes_for_human: 'Provides Gesture Detection (demographics)' } ] }
