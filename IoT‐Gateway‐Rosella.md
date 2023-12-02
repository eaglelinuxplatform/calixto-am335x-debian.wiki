## **Host System Requirements** ##

   Host machine running a GNU/Linux OS preferably Ubuntu 16.04 

   >Please ensure you have git installed in your host machine

    $ sudo apt-get install git

> Download Cross Compiler Tool

```
$ cd /opt
$ wget https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/downloads/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz
$ tar -xvf gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz

```

 > Clone the Debian repository

```
$ cd /home/{USER}/                #USER -- user name of the host machine
$ mkdir calixto_workdir
$ cd calixto_workdir
$ git clone https://github.com/eaglelinuxplatform/calixto-am335x-debian.git
$ cd calixto-am335x-debian
$ git checkout 4.19.94
$ cd ..
```

 > Clone the Linux Source Repository

```
$ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/linux-calixto-am335x.git
$ cd linux-calixto-am335x
$ git checkout 4.19.94
```

> Copy configuration and device tree files [Check Gateway's DDR configuration and select config directory]

```
$ cp ../calixto-am335x-debian/linux-configs/IoT-gateway-rosella{DDR}/iot_gateway_rosella_defconfig arch/arm/configs/    #{DDR} values are 256, 512, 1024
$ cp ../calixto-am335x-debian/linux-configs/IoT-gateway-rosella{DDR}/iot-gateway-rosella.dts arch/arm/boot/dts/
```

  > Download and copy the Debian filesystem to image directory [Check Gateway's DDR configuration and select image directory]

* [Debian11 Bullseye](https://drive.google.com/file/d/1HQ86UJhXkw5f4OQl7hHIUYguJUsjhHgq/view?usp=drive_link)

```
$ cd ../calixto-am335x-debian/calixto-images/IoT-gateway-rosella{DDR}/           #{DDR} values are 256, 512, 1024
$ cp /home/{USER}/Downloads/rootfs.tar ./                  #USER -- user name of the host machine

```

## **Compiling the Linux Kernel** ##

 > Enter into Linux Kernel directory

```
$ cd /home/{USER}/calixto_workdir/linux-calixto-am335x

```

> Setting Up ToolChain for Building Kernel

```
$ export PATH=/opt/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux/bin:$PATH
$ export ARCH=arm
$ export CROSS_COMPILE=arm-linux-gnueabihf-

```

> Setting up the Kernel configuration for first time

```
$ make distclean
$ make iot_gateway_rosella_defconfig 
```

>Compiling Kernel Source, Device tree and Kernel modules

```
If any Configuration to be add in Kernel follow the below command
------------------------------------------------------------------
$ make menuconfig

Compile the Kernel
---------------------
$ make

Compile DTB Files
-----------------
$ make dtbs iot-gateway-rosella.dtb

Compile the Kernel modules
---------------------------
$ make modules

```

## **SD Card preperation** ##

 > Insert SD card to Host and run sd card preperation script. (SD Card size should be 4GB minimum)

```
$ cd /home/{USER}/calixto_workdir/calixto-am335x-debian/calixto-images/IoT-gateway-rosella{DDR}/               #DDR values are 256, 512, 1024
$ chmod +x create-sdcard-boot.sh
$ ./create-sdcard-boot.sh

Follow the instruction in Script. 

```

 > Copy Kernel image and Device tree binary files to SD card

```
Remove SD card and Re-insert again

$ cd /home/{USER}/calixto_workdir/linux-calixto-am335x                                                 #USER -- user name of the host machine
$ cp arch/arm/boot/zImage /media/{USER}/rootfs/boot/                             
$ cp arch/arm/boot/dts/iot-gateway-rosella.dtb /media/{USER}/rootfs/boot/am335x-calixto-stamp-nxt.dtb     
```

 > Install Kernel modules

```
$ make modules_install INSTALL_MOD_PATH=/media/{USER}/rootfs             #USER -- user name of the host machine
```

## **Board power up and booting** ##

   > Insert SD card on SD card connector 

   > Connect 5V DC power supply to Power Jack(J1 connector)

```
Login details
-----------------------------------
Root Username : root 
Root Password : root 

Default Username : calixto_admin
Default Password : calixto123
```
   > Connect Gateway to network using LAN Cable or connect Gateway to PC using "USB to UART convertor" on connector J7

```
LAN settings
----------------------------------
Software: Putty
Host    : calixto-debian.local
Port    : 22

Uart settings
-----------------------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```