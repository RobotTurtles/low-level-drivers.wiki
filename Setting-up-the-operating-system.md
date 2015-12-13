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
1. Make sure you have the latest packages, and upgrade the software to the latest. You'll want to type "Y" to acknowledge the following when prompted.

    sudo apt-get update
    sudo apt-get upgrade

1. Update your Raspberry Pi Firmware (The software on the board itself):

    sudo apt-get install rpi-update      # This gets the rpi-update software
    sudo rpi-update                      # This does the actual update, our current version is rpi-4.1.15-v7+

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

### Before installing OpenCV

1. Make sure pip was installed (earlier in instructions)
1. Install numpy: "sudo pip install numpy" (Note this will take awhile, at least 30 minutes)

#### Installing OpenCV

Here is a reference url (Which I borrowed somewhat from):http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/


1. On the command line, first start by installing OpenCV build libraries: "sudo apt-get install libopencv-dev"
1. make a directory: /home/pi/builds
1. change into that directory, "cd /home/pi/builds"
1. Clone the latest git repo: "git clone https://github.com/Itseez/opencv.git"
1. cd opencv
1. mkdir release
1. cd release
1. ccmake ../
1. Press "c" to start the configuration process.

At this point, you'll need to change the options to match what our "official" CV is. The most important thing to change is to enable using opengl, this allows us to take advantage of the Pi's graphics processor. There are likely lots of other changes coming down the pipe, but the below will always reflect our "latest" and "greatest" understanding.

     ANT_EXECUTABLE                   ANT_EXECUTABLE-NOTFOUND                                       
     BUILD_CUDA_STUBS                 OFF                                                           
     BUILD_DOCS                       ON                                                            
     BUILD_EXAMPLES                   OFF                                                           
     BUILD_JASPER                     OFF                                                           
     BUILD_JPEG                       OFF                                                           
     BUILD_OPENEXR                    OFF                                                           
     BUILD_PACKAGE                    ON                                                            
     BUILD_PERF_TESTS                 ON                                                            
     BUILD_PNG                        OFF                                                           
     BUILD_SHARED_LIBS                ON                                                            
     BUILD_TBB                        OFF                                                           
     BUILD_TESTS                      ON                                                            
     BUILD_TIFF                       OFF                                                           
     BUILD_WITH_DEBUG_INFO            ON                                                            
     BUILD_WITH_DYNAMIC_IPP           OFF
     BUILD_ZLIB                       OFF                                                           
     BUILD_opencv_apps                ON                                                            
     BUILD_opencv_calib3d             ON                                                            
     BUILD_opencv_core                ON                                                            
     BUILD_opencv_features2d          ON                                                            
     BUILD_opencv_flann               ON                                                            
     BUILD_opencv_highgui             ON                                                            
     BUILD_opencv_imgcodecs           ON                                                            
     BUILD_opencv_imgproc             ON                                                            
     BUILD_opencv_ml                  ON                                                            
     BUILD_opencv_objdetect           ON                                                            
     BUILD_opencv_photo               ON                                                            
     BUILD_opencv_shape               ON                                                            
     BUILD_opencv_stitching           ON                                                            
     BUILD_opencv_superres            ON                                                            
     BUILD_opencv_ts                  ON                                                            
     BUILD_opencv_video               ON                                                            
     BUILD_opencv_videoio             ON                                                            
     BUILD_opencv_videostab           ON                                                            
     BUILD_opencv_world               OFF                                                           
     BZIP2_LIBRARIES                  BZIP2_LIBRARIES-NOTFOUND                       
     CLAMDBLAS_INCLUDE_DIR            CLAMDBLAS_INCLUDE_DIR-NOTFOUND                                
     CLAMDBLAS_ROOT_DIR               CLAMDBLAS_ROOT_DIR-NOTFOUND                                   
     CLAMDFFT_INCLUDE_DIR             CLAMDFFT_INCLUDE_DIR-NOTFOUND                                 
     CLAMDFFT_ROOT_DIR                CLAMDFFT_ROOT_DIR-NOTFOUND                                    
     CMAKE_BUILD_TYPE                                                                               
     CMAKE_CONFIGURATION_TYPES        Debug;Release                                                 
     CMAKE_INSTALL_PREFIX             /usr/local                                                    
     CUDA_BUILD_CUBIN                 OFF                                                           
     CUDA_BUILD_EMULATION             OFF                                                           
     CUDA_HOST_COMPILER               /usr/bin/gcc                                                  
     CUDA_SDK_ROOT_DIR                CUDA_SDK_ROOT_DIR-NOTFOUND                                    
     CUDA_SEPARABLE_COMPILATION       OFF                                                           
     CUDA_TOOLKIT_ROOT_DIR            CUDA_TOOLKIT_ROOT_DIR-NOTFOUND                                
     CUDA_VERBOSE_BUILD               OFF                                                           
     DOXYGEN_BUILD                    DOXYGEN_BUILD-NOTFOUND                                        
     EIGEN_INCLUDE_PATH               /usr/include/eigen3                                           
     ENABLE_COVERAGE                  OFF                                                           
     ENABLE_IMPL_COLLECTION           OFF                                                           
     ENABLE_NEON                      OFF                                                           
     ENABLE_NOISY_WARNINGS            OFF                                                           
     ENABLE_OMIT_FRAME_POINTER        ON                                                            
     ENABLE_PRECOMPILED_HEADERS       ON                                                            
     ENABLE_PROFILING                 OFF                                                           
     ENABLE_SOLUTION_FOLDERS          OFF                                                           
     ENABLE_VFPV3                     OFF                                                           
     EXECUTABLE_OUTPUT_PATH           /home/pi/builds/opencv/release/bin       
     GENERATE_ABI_DESCRIPTOR          OFF                     
     GIGEAPI_INCLUDE_PATH             GIGEAPI_INCLUDE_PATH-NOTFOUND                                 
     GIGEAPI_LIBRARIES                GIGEAPI_LIBRARIES-NOTFOUND                                    
     INSTALL_CREATE_DISTRIB           OFF                                                           
     INSTALL_C_EXAMPLES               OFF                                                           
     INSTALL_PYTHON_EXAMPLES          OFF                                                           
     INSTALL_TESTS                    OFF                                                           
     INSTALL_TO_MANGLED_PATHS         OFF                                                           
     OPENCV_CONFIG_FILE_INCLUDE_DIR   /home/pi/builds/opencv/release                                
     OPENCV_EXTRA_MODULES_PATH                                                                      
     OPENCV_WARNINGS_ARE_ERRORS       OFF                                                           
     OPENEXR_INCLUDE_PATH             /usr/include/OpenEXR                                          
     PVAPI_INCLUDE_PATH               PVAPI_INCLUDE_PATH-NOTFOUND                                   
     PYTHON2_EXECUTABLE               /usr/bin/python2.7                                            
     PYTHON2_INCLUDE_DIR              /usr/include/python2.7
     PYTHON2_INCLUDE_DIR2                                                                           
     PYTHON2_LIBRARY                  /usr/lib/arm-linux-gnueabihf/libpython2.7.so
     PYTHON2_LIBRARY_DEBUG                                                                          
     PYTHON2_NUMPY_INCLUDE_DIRS       
     PYTHON2_PACKAGES_PATH                                              
     PYTHON3_EXECUTABLE                                                             
     PYTHON3_INCLUDE_DIR                                                                            
     PYTHON3_INCLUDE_DIR2                                                                           
     PYTHON3_LIBRARY                                                                                
     PYTHON3_LIBRARY_DEBUG                                                                          
     PYTHON3_NUMPY_INCLUDE_DIRS       
     PYTHON3_PACKAGES_PATH            
     VTK_DIR                          VTK_DIR-NOTFOUND                                              
     WEBP_INCLUDE_DIR                 WEBP_INCLUDE_DIR-NOTFOUND                                     
     WITH_1394                        ON                                                            
     WITH_CLP                         OFF                                                           
     WITH_CUBLAS                      OFF                                                           
     WITH_CUDA                        ON                                                            
     WITH_CUFFT                       ON                                                            
     WITH_EIGEN                       ON                                                            
     WITH_FFMPEG                      ON                                                            
     WITH_GDAL                        OFF                                                           
     WITH_GIGEAPI                     ON                                                            
     WITH_GPHOTO2                     ON
     WITH_GSTREAMER                   ON                                                            
     WITH_GSTREAMER_0_10              OFF                                                           
     WITH_GTK                         ON                                                            
     WITH_GTK_2_X                     OFF                                                           
     WITH_JASPER                      ON                                                            
     WITH_JPEG                        ON                                                            
     WITH_LIBV4L                      ON                                                            
     WITH_NVCUVID                     OFF                                                           
     WITH_OPENCL                      ON                                                            
     WITH_OPENCLAMDBLAS               ON                                                            
     WITH_OPENCLAMDFFT                ON     
     WITH_OPENCL_SVM                  OFF                                                  
     WITH_OPENEXR                     ON                                                            
     WITH_OPENGL                      ON                                                            
     WITH_OPENMP                      OFF                                                           
     WITH_OPENNI                      OFF                                                           
     WITH_OPENNI2                     OFF                                                           
     WITH_PNG                         ON
     WITH_PTHREADS_PF                 ON                                           
     WITH_PVAPI                       ON                                                            
     WITH_QT                          OFF                                                           
     WITH_TBB                         OFF                                                           
     WITH_TIFF                        ON                                                            
     WITH_UNICAP                      OFF                                                           
     WITH_V4L                         ON   
     WITH_VA                          OFF
     WITH_VA_INTEL                    OFF                                     
     WITH_VTK                         ON                                                            
     WITH_WEBP                        ON                                                            
     WITH_XIMEA                       OFF                                                           
     WITH_XINE                        OFF                                                         


Note: Hit "c" again after making any edits to be able to generate the code.

Once you have the config file complete, use "g" to generate the makefile.

The remaining steps are:

1. "Make" the distribution, but use a flag to make it go faster: make -j4, this will likely take 2-3 hours
1. Install opencv, sudo make install
1. Load the configuration, sudo ldconfig