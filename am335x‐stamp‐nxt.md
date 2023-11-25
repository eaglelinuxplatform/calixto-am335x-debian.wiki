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
$ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/calixto-am335x-debian.git/
$ cd calixto-am335x-debian
```

> Clone the U-boot Source Repository

```
$ git clone https://bitbucket.org/calixtolinuxplatform/u-boot-2013.10-calixto.git

```

 > Clone the Linux Source Repository

```
$ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/linux-calixto-am335x.git
$ cd linux-calixto-am335x
$ git checkout 4.1.18

```


> Copy configuration and device tree files [Check SOM's DDR configuration and select config directory]

```
$ cp ../linux-4.1.18_configs/stamp-nxt{DDR}/calixto_stamp_nxt_defconfig arch/arm/configs/    #DDR values are 256, 512, 1024
$ cp ../linux-4.1.18_configs/stamp-nxt{DDR}/am335x-calixto-stamp-nxt.dts arch/arm/boot/dts/
```

  > Download and copy the Debian filesystem to image directory [Check SOM's DDR configuration and select image directory]

* [Debian10 Buster](https://drive.google.com/file/d/1yU7ObDoQWC9lnNHMHio6iCGytJocfjGj/view?usp=sharing)
* [Debian11 Bullseye](https://drive.google.com/file/d/1QPTUzBgvakrcRSoDc-XF3MUZtN7fhZo0/view?usp=sharing)

```
$ cd ../calixto-image/stamp-nxt{DDR}/           #DDR values are 256, 512, 1024
$ cp /home/{USER}/Downloads/rootfs.tar ./       #USER -- user name of the host machine

```



## **Compiling the Uboot** ##

> Enter into U-boot directory

```
$ cd ../../u-boot-2013.10-calixto

```

> Setting Up ToolChain for Building U-boot

```
$ export PATH=/opt/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux/bin:$PATH
$ export ARCH=arm
$ export CROSS_COMPILE=arm-linux-gnueabihf-

```

>Setting up the U-boot configuration for first time

```
$ make clean
$ make make am335x_calixto_stamp_nxt_ddr{DDR}_config     #DDR values are 256, 512, 1024  
```

>Compiling U-boot Source

```
$ make
```


## **Compiling the Linux Kernel** ##

 > Enter into Linux Kernel directory

```
$ cd ../../linux-calixto-am335x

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
$ make calixto_stamp_nxt_defconfig 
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
$ make dtbs am335x-calixto-stamp-nxt.dtb

Compile the Kernel modules
---------------------------
$ make modules

```

## **SD Card preperation** ##

 > Insert SD card to Host and run sd card preperation script. (SD Card size should be 4GB minimum)

```
$ cd ../calixto-images/stamp-nxt{DDR}/               #DDR values are 256, 512, 1024
$ chmod +x create-sdcard-boot.sh
$ ./create-sdcard-boot.sh

Follow the instruction in Script. 

```

 > Copy Kernel image and Device tree binary files to SD card

```
Remove SD card and Re-insert again

$ cd ../../linux-calixto-am335x/
$ cp arch/arm/boot/zImage /media/{USER}/rootfs/boot/                             #USER -- user name of the host machine
$ cp arch/arm/boot/dts/am335x-calixto-stamp-nxt.dtb /media/{USER}/rootfs/boot     
```

 > Install Kernel modules

```
$ make modules_install INSTALL_MOD_PATH=/media/{USER}/rootfs             #USER -- user name of the host machine
```

## **Board power up and booting** ##

   > Insert SD card on SD card connector 

   > Connect 12V DC power supply to J1 connector

```
Login details
-----------------------------------
Root Username : root 
Root Password : root 

Default Username : calixto_admin
Default Password : calixto123
```
   > Connect Gateway to your network using LAN Cable / USB to UART convertor on connector J3

```
LAN settings
----------------------------------
Software: Putty
Host    : CalixtoIoTGateway.Local
Port    : 22

Uart settings
-----------------------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```