# Pre-requisites
Before you start, please make sure you have the following:
- A Raspberry Pi (Currently Raspberry Pi 2 is preferred, though we are investigating the Raspberry Pi Zero. While any Pi should work, this guide targets the Raspberry Pi 2)
- A SD Card (that can fit your Pi), minimum recommended size is 8GB
- [Optional] A Raspberry Pi compatible wifi card. We have used the Edimax EW-7811Un, : http://www.amazon.com/gp/product/B003MTTJOY
- A means to connect power the Raspberry Pi, and connect to the internet
- A separate computer with a USB drive that you can use to burn the Raspbian image
- A computer with ssh capabilities (For windows, you can simply download putty: http://www.chiark.greenend.org.uk/~sgtatham/putty/

# Getting started
## Setup a bootable image
- Download the latest raspbian image here: https://www.raspberrypi.org/downloads/raspbian/, The latest version I have used was Kernel Version 4.1, released 2015-11-21
- Burn the image to the SD Card, details on how to do that are here: https://www.raspberrypi.org/documentation/installation/installing-images/README.md
- Congrats! You now have something you can boot with and log into
## Connect to your Raspberry Pi
- Connect your Raspberry Pi via an Ethernet cable to your network (Usually just plug it into your wifi router)
- Determine your raspberry pi's ip address/hostname (You have to do this by either going to the config page for your wifi router, or if you are lucky you can just try using the "ping" command at a terminal to ping "rapsberrypi" and it *might* work)
- "ssh" into your raspberry pi (windows users can use putty), using the hostname above
- To log into your raspberry pi, by default the userid is "pi" and the password is "raspberry". 

## Configure your Raspberry Pi
### Ensuring everything is "up to date"
First things first, you'll want to update your raspberry pi software to be "up to date", to do so, you'll want to do the following:

1. Run the Raspberry Config program to expand the file system to the size of your sd card

     sudo raspi-config

1. Select the first option "Expand Filesystem"
1. Say okay, and allow it to reboot
1. Make sure you have the latest packages, and upgrade the software to the latest. You'll want to type "Y" to acknowledge the that you are doing an upgrade.

    sudo apt-get update

    sudo apt-get upgrade

1. Update your Raspberry Pi Firmware (The software on the board itself):
The first step installs software that helps update your RPI software, the second one does the update itself.

    sudo apt-get install rpi-update      
    sudo rpi-update                     

1. Reboot your pi, "sudo reboot"

### [Optional] Configuring Wifi

1. uninstall dhcpcd5, "sudo apt-get remove dhcpcd5" (This was causing a conflict with wicd-curses)
1. install "wicd-curses", "sudo apt-get install wicd-curses"
1. Launch wicd-curses by running "sudo wicd-curses"
1. Look for your wifi network, once you see it use the up/down arrows to highlight it
1. Use the "right arrow" to "configure" the network, in particular if you use a wifi password, you'll want to enter it here. Also select "connect automatically". Hit "F10" to save.
1. Type "C" (Note it being capital) to connect and verify it works, you should see in red text "connected" at the bottom of the screen
1. Go ahead and exit out of wicd-cureses by typing "Q"

### Basic Raspbian Environment Setup

#### Install some basic developer tools (Type "Yes" when prompted):

    sudo apt-get install build-essential git cmake pkg-config

#### Install Pip (This is Python's package management system)

    sudo apt-get install python-dev
    curl -O https://bootstrap.pypa.io/get-pip.py
    sudo python get-pip.py

## Installing the Motor Drivers
### Install Servo Blaster
1. Go to your "home" directory on the pi (You can type "cd ~" to get there )
1. Clone the low level repository via the following command: git clone https://github.com/RobotTurtles/low-level-drivers.git 
1. cd into the "low-level-drivers/ServoBlaster/user" directory, "cd low-level-drivers/ServoBlaster/user"
1. "Make" servod, "make servod"
1. "Make Install", "sudo make install"

### [Optional] Verify Servo Blaster is working

1. Connect your raspberry pi to batteries and the servos (You don't need to seal the shell)
1. on the command line, type the following: 

    echo 1=60% > /dev/servoblaster

1. The left motor should move
1. To test the right motor, type: 

    echo 0=60% > /dev/servoblaster

For more information on calibrating the servos, refer to the mid-level-routines area: https://github.com/RobotTurtles/mid-level-routines/wiki/Installing-the-Mid-Level-Routines

## Installing OpenCV

Before installing OpenCV, ensure that you have already installed the dev tools above. 

The instructions below are adapted from Pyimagesearch.com, original article is here: http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/

Note: We skip virtual environment setup, as we will be running this semi-autonomously

### Installing all Dependencies

1. Install image I/O packages, Video I/O packages, and some libraries to help performance.

    sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libatlas-base-dev gfortran

1. Install the Python Header Files

    sudo apt-get install python2.7-dev python3-dev

### Grab CV source code

    cd ~
    wget -O opencv.zip https://github.com/Itseez/opencv/archive/2.4.12.3.zip
    unzip opencv.zip

### Grab CV Contrib Repo

    wget -O opencv_contrib.zip https://github.com/Itseez/opencv_contrib/archive/2.4.12.3.zip
    unzip opencv_contrib.zip

### Install Numpy
Numpy takes about 30 minutes to install

    sudo pip install numpy

### Compile and install OpenCV

#### Setup Configuration File
    cd ~/opencv-3.0.0/
    mkdir build
    cd build
    cmake -D CMAKE_BUILD_TYPE=RELEASE \
          -D CMAKE_INSTALL_PREFIX=/usr/local \
          -D INSTALL_C_EXAMPLES=ON \
          -D INSTALL_PYTHON_EXAMPLES=ON \
          -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-3.0.0/modules \
          -D BUILD_EXAMPLES=ON \
          -D WITH_TBB=ON \
          -D BUILD_TBB=ON \
          -D WITH_OPENGL=ON ..
#### Verify Configuration File is correct
    --   OpenCL:
    --     Version:                     dynamic
    --     Include path:                /home/pi/opencv-3.0.0/3rdparty/include/opencl/1.2
    --     Use AMDFFT:                  NO
    --     Use AMDBLAS:                 NO
    -- 
    --   Python 2:
    --     Interpreter:                 /usr/bin/python2.7 (ver 2.7.9)
    --     Libraries:                   /usr/lib/arm-linux-gnueabihf/libpython2.7.so (ver 2.7.9)
    --     numpy:                       /usr/local/lib/python2.7/dist-packages/numpy/core/include (ver 1.10.1)
    --     packages path:               lib/python2.7/dist-packages
    -- 
    --   Python 3:
    --     Interpreter:                 /usr/bin/python3.4 (ver 3.4.2)
    -- 

The output should look like the above (as well as lots of other things)

#### Make and Install OpenCV
Note, the "make" step below will take about 1.5 hours.

    make -j4
    sudo make install
    sudo ldconfig

#### Verify OpenCV was installed correctly
    ls -l /usr/local/lib/python2.7/dist-packages

Verify that "cv2.so" is present

## Install ZBar (ZBar Light)
Install zbar libraries:

    sudo apt-get install libzbar0 libzbar-dev
    sudo pip install zbarlight