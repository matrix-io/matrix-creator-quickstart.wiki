MALOS-eye is a component that exposes computer vision capabilities. At the moment it can be used by MATRIX-OS (or other programs) to get demographics data.

This document is work in progress. It shows how to install MALOS-eye from scratch, starting from a Raspbian image. If you already did the [Getting started](2.-Getting-Started) instructions and you are experienced with Linux you might need to adjust some of the instructions.

First, let's initialize the system adding the package repository.

    echo "deb http://packages.matrix.one/matrix-creator/ ./" | sudo tee --append /etc/apt/sources.list

Now let's update the packages.

    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot

You need to reboot because the Linux kernel will be updated and we need to use the new kernel with a new module.

Now install required packages.

    sudo apt-get install malos-eye git libzmq3-dev

