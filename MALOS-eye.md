TODO: Replace references to "https://github.com/arhuaco/" once we move the code to the official repo.

Requirements: Raspberry PI 2 or 3 with camera installed.

MALOS-eye is a component that exposes computer vision capabilities. At the moment it can be used by MATRIX-OS (or other programs) to get demographics data.

This document is work in progress. It shows how to install MALOS-eye from scratch, starting from a Raspbian image. If you already did the [Getting started](2.-Getting-Started) instructions and you are experienced with Linux you can skip some of the instructions.

First, let's initialize the system adding the package repository.

    echo "deb http://packages.matrix.one/matrix-creator/ ./" | sudo tee --append /etc/apt/sources.list

Now let's update the packages.

    sudo apt-get update
    sudo apt-get upgrade

Now enable the camera and reboot (You can reboot from raspi-config or with "sudo reboot").
 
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

Now let's get demographics data! This will send faces to the cloud, where the server will try to detect emotion, age, gender and face orientation. The faces are not being stored in the server.

    sudo modprobe bcm2835-v4l2 # This gets us /dev/video0
    node test_query_demographics.js

Get the camera pointing to a face with the right orientation (the face can't be very close) and watch the output.

You'll get a protocol buffer for each detection where the person is looking at the camera.

TODO: Explain the output and/or improve it.

    { rect_detection:
       [ { algorithm: 'DEFAULT',
           location: null,
           tag: 'FACE',
           confidence: 0,
           facial_recognition: [Object],
           image: <Buffer >,
           image_small: <Buffer > } ],
      image: <Buffer >,
      image_small: <Buffer > }
    [ { tag: 'GENDER',
        confidence: 0,
        age: 0,
        gender: 'FEMALE',
        emotion: 'ANGRY',
        face_signature: [],
        face_id: '',
        pose_yaw: 0,
        pose_roll: 0,
        pose_pitch: 0,
        basic_feature: null },
      { tag: 'EMOTION',
        confidence: 0,
        age: 0,
        gender: 'MALE',
        emotion: 'CALM',
        face_signature: [],
        face_id: '',
        pose_yaw: 0,
        pose_roll: 0,
        pose_pitch: 0,
        basic_feature: null },
      { tag: 'AGE',
        confidence: 0,
        age: 28,
        gender: 'MALE',
        emotion: 'CALM',
        face_signature: [],
        face_id: '',
        pose_yaw: 0,
        pose_roll: 0,
        pose_pitch: 0,
        basic_feature: null },
      { tag: 'HEAD_POSE',
        confidence: 0,
        age: 0,
        gender: 'MALE',
        emotion: 'ANGRY',
        face_signature: [],
        face_id: '',
        pose_yaw: -0.025157811120152473,
        pose_roll: -0.07877098023891449,
        pose_pitch: -0.11271196603775024,
        basic_feature: null } ]

This is a draft. It will be improved very soon.