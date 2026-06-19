### Flashing Image to EMMC via Ethernet:

Prior to proceeding with this step, a TFTP server must be configured.


#### Setting Up a TFTP Server on Ubuntu

This guide covers how to install, configure, and start a TFTP server on an Ubuntu host using the `tftpd` and `xinetd` packages.

While there are several TFTP server alternatives available for Ubuntu, the `tftpd` or `tftpd-hpa` packages are the most recommended. The instructions below focus on the `tftpd` setup.

---

### 1. Installation

To install the necessary packages for the TFTP server and client tools, run the following command in your terminal:

```bash
sudo apt-get update && sudo apt-get install xinetd tftpd tftp
````

configure the TFTP server, create /etc/xinetd.d/tftp with the following contents:

```bash
service tftp
{
protocol        = udp
port            = 69
socket_type     = dgram
wait            = yes
user            = nobody
server          = /usr/sbin/in.tftpd
server_args     = /tftpboot
disable         = no
}
```

The directory used for the TFTP server can be changed using the server_args variable. The example shown here assumes that TFTP server's base directory is tftpboot located at /tftpboot

Run the following to create the TFTP server's base directory and allow anyone to access it:
```bash
 $ mkdir /tftpboot
 $ chmod -R 777 /tftpboot
 $ chown -R nobody /tftpboot
```
Now restart the xinetd daemon to enable the server:
```bash
 $ service xinetd restart
```
Note : after setting up TFTP server for the first time,you may even have to restart the system .

- Change Ethernet IPv4 Settings in the host machine.

Open Network Connections Window(Go to VPN Connections->Configure VPN).

Edit Wired Connection 1 (Ethernet->Wired Connection 1->Edit).

Change Method in IPv4 Setting as Shared to Other Computers and Save it.

- Restart the host machine.
##### - Ensure that the following files are copied from the calixto-am335x-debian/flasher/{SOM} directory to the /tftp directory.

```bash
Device tree (example: am335x-calixto-nxt.dtb)
flasher.sh
Root filesystem (example: rootfs.tar)
zImage
```

### 2. Connect ethernet cable from host to target board.


On target set to boot from ethernet for flashing.

It can be set from u-boot prompt by.

```bash
 U-Boot# setenv boot_targets flasher
 U-Boot# saveenv
 U-Boot# boot
```
Once the flashing procedure is complete restart the target board.

