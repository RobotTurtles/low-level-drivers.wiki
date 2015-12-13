# Pre-requisites
Before you start, please make sure you have the following:
- A Raspberry Pi (Currently Raspberry Pi 2 is preferred, though we are investigating the Raspberry Pi Zero. Any Pi should work)
- A SD Card (that can fit your Pi), minimum recommended size is 8GB
- [Optional] A raspberry pi compatible wifi card. We have used the Edimax EW-7811Un, : http://www.amazon.com/gp/product/B003MTTJOY
- A means to connect power the Raspberry Pi, and connect to the internet
- A separate computer with a USB drive that you can use to burn the raspberry pi image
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

## Configure your raspberry pi
### Ensuring everything is "up to date"
First things first, you'll want to update your raspberry pi software to be "up to date", to do so, you'll want to do the following:

1. type "sudo apt-get update", the screen should scroll past while it gets updates
1. type "sudo apt-get upgrade", it will give you a prompt to ask if you really want to upgrade, hit "Y" for yes

### [Optional] Configuring Wifi

1. uninstall dhcpcd5, "sudo apt-get remove dhcpcd5" (This was causing a conflict with wicd-curses)
1. install "wicd-curses", "sudo apt-get install wicd-curses"
1. Launch wicd-curses by running "sudo wicd-curses"
1. Look for your wifi network, once you see it use the up/down arrows to highlight it
1. Use the "right arrow" to "configure" the network, in particular if you use a wifi password, you'll want to enter it here. Also select "connect automatically". Hit "F10" to save.
1. Type "C" (Note it being capital) to connect and verify it works, you should see in red text "connected" at the bottom of the screen
1. Go ahead and exit out of wicd-cureses by typing "Q"

### Basic environment settings

There is a set of software that you need to have in the base for everything to work. These include things like git. Here is what you need to do: 

#### Get Pip

1.  sudo apt-get install python-dev
1. curl -O https://bootstrap.pypa.io/get-pip.py
1. sudo python get-pip.py

#### Install Git

1. sudo apt-get install git

## Turtle Specific Basics
### Install Servo Blaster
1. Go to your "home" directory on the pi (You can type "cd ~" to get there )
1. Clone the low level repository via the following command: git clone https://github.com/RobotTurtles/low-level-drivers.git 
1. cd into the "low-level-drivers/ServoBlaster/user" directory, "cd low-level-drivers/ServoBlaster/user"
1. "Make" servod, "make servod"
1. "Make Install", "sudo make install"

### [Optional] Verify Servo Blaster is working

1. Connect your raspberry pi to batteries and the servos (You don't need to seal the shell)
1. on the command line, type the following: echo 1=60% > /dev/servoblaster
1. The left motor should move
1. To test the right motor, use: echo 0=60% > /dev/servoblaster

### Install the "mid-level-routines"

1. Clone the mid-level-routines library: git clone https://github.com/RobotTurtles/mid-level-routines.git

#### Configure the servos
For this step, you'll need a screw driver that can fit your servos, as well as the basic robot parts (no webcam needed yet)

1. cd into the "mid-level-routines" folder
1. Execute the "Robot Config" python script, "python RobotConfig.py"
1. Ideally "nothing should happen", ie the motors are fully calibrated. To verify, adjust a servo slightly to force the motor to start moving. 
1. If the motor(s) is moving, you want to adjust the motor until neither motor is moving at all

### Getting Vision working

#### Installing OpenCV

1. Install numpy: sudo pip install numpy