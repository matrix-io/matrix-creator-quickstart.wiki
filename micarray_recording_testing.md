Update and upgrade

    sudo apt-get update
    sudo apt-get upgrade


Install Alsa tools an sox utility

    sudo apt-get install sox alsa-utils 

Run the volumen control

    alsamixer

Install and compile the MATRIX Creator's hardware abstraction layer

    git clone https://github.com/matrix-io/matrix-creator-hal.git
    cd matrix-creator-hal 
    mkdir build && cd build
    cmake ..
    make

cd demos

./micarray_recorder

ls -1 *raw

sox -r 16000 -c 1 -e signed -c 1 -e signed -b 16 mic_16000_s16le_channel_0.raw channel_0.wav

aplay channel_0.wav

