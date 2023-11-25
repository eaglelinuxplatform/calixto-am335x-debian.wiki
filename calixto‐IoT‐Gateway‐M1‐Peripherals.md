## **Functional/Interface** ##

   > User LED - Status1 
```
LED Trigger off
-------------------------------------------------
$ echo "none" > /sys/class/leds/led1/trigger

LED ON
-------------------------------------------------
$ echo 255 > /sys/class/leds/led1/brightness

LED OFF
-------------------------------------------------
$ echo 0 > /sys/class/leds/led1/brightness

```
   > User LED - Status2 
```
LED Trigger off
-------------------------------------------------
$ echo "none" > /sys/class/leds/led2/trigger

LED ON
-------------------------------------------------
$ echo 255 > /sys/class/leds/led2/brightness

LED OFF
-------------------------------------------------
$ echo 0 > /sys/class/leds/led2/brightness

```

   > Isolated RS485 Interface - maximum baudrate 460800

```
RS485 channel 1
--------------------------
$ microcom -s 115200 /dev/ttyO3


RS485 channel 2
--------------------------
$ microcom -s 115200 /dev/ttyO4
 
```

   > RS232 Interface 

```
RS232 channel 1
--------------------------
$ microcom -s 115200 /dev/ttyO2


RS232 channel 2
--------------------------
$ microcom -s 115200 /dev/ttyO5
 
```

   > Isolated ADC Interface 

```
Set the Data rate and bit
--------------------------
$ echo 15 > /sys/bus/iio/devices/iio:device0/in_voltage_sampling_frequency
    
ADC channel 1
--------------------------
$ cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw


ADC channel 2
--------------------------
 $ cat /sys/bus/iio/devices/iio:device0/in_voltage1_raw
 
```


   > Isolated Digital input 

```
Channel 1
--------------------------
$ echo 88 > /sys/class/gpio/export
$ echo "in" > /sys/class/gpio/gpio88/direction
$ cat /sys/class/gpio/gpio88/value


channel 2
--------------------------
$ echo 89 > /sys/class/gpio/export
$ echo "in" > /sys/class/gpio/gpio89/direction
$ cat /sys/class/gpio/gpio89/value

```

   > Relay outpt 

```
Channel 1
--------------------------
$ echo 86 > /sys/class/gpio/export
$echo "out" > /sys/class/gpio/gpio86/direction

Relay close
$ echo 1 > /sys/class/gpio/gpio86/value

Relay open
$ echo 0 > /sys/class/gpio/gpio86/value


channel 2
--------------------------
$ echo 87 > /sys/class/gpio/export
$echo "out" > /sys/class/gpio/gpio87/direction

Relay close
$ echo 1 > /sys/class/gpio/gpio87/value

Relay open
$ echo 0 > /sys/class/gpio/gpio87/value


```

  > Wifi interface commands

```
List all entries in the table (includes UUIDs)
------------------------------------------------------------------
$ nmcli c

Down Wi-Fi link
------------------------------------------------------------------
$ nmcli c down uuid af262622-3480-40c3-a82c-d99b23742a73

Delete Entry from the table
------------------------------------------------------------------
$ nmcli c delete uuid af262622-3480-40c3-a82c-d99b23742a73

Connect normally through DHCP
------------------------------------------------------------------
$ nmcli device wifi con "SSID" password "PASS"

Connect with static IP
-------------------------------------------------------------------
$ nmcli con add con-name "TEST" type wifi ifname wlan0 ssid "SSID" -- wifi-sec.key-mgmt wpa-psk wifi-sec.psk "PASS" ipv4.method manual ipv4.address 192.168.31.240/16 ipv4.dns 8.8.8.8,8.8.8.4 ipv4.gateway 192.168.31.1

```

  > Ethernet interface commands

```
List all the interfaces
--------------------------------------
$ ifconfig -a

Connect to network using DHCP
--------------------------------------
$ dhclient eth0

```

  > 3G/4G interface commands

```
Set access point name of your network operator
--------------------------------------
$ nano /etc/NetworkManager/system-connections/MyModem
  set aceess point name to "apn" field and save

Enable modem
--------------------------------------
$ mmcli -m 0 -e

Add following command on your init script 
------------------------------------------------------
$ echo "2cb7 0001 ff" > /sys/bus/usb-serial/drivers/option1/new_id

```