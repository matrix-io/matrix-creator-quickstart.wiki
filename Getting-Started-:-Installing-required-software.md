Welcome to the MATRIX Creator! To enjoy you new board you’ll need to set it up. First, you need to have Raspbian installed on your Raspberry Pi. If you don’t have it, you can [https://www.raspberrypi.org/downloads/raspbian/](download) the Raspbian distribution from  and [https://www.raspberrypi.org/documentation/installation/installing-images/README.md](follow the instructions).

Then you need to install the software that will allow you to program the MATRIX Creator. To do it, you need to configure APT. The following steps should do it:

    echo "deb http://packages.matrix.one/matrix-creator/ ./" | sudo tee --append /etc/apt/sources.list
    sudo apt-get update
    sudo apt-get install xc3sprog matrix-creator-openocd