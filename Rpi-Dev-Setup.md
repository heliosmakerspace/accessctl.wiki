####Getting it to work - what worked for me (@Alex-II) 

##### Raspberry Pi Model
Model B+

##### OS
I installed Raspbian Jessie

My version looks like this:

```
pi@raspberrypi:~ $ cat /etc/debian_version
8.0
```


```
pi@raspberrypi:~ $ uname -a
Linux raspberrypi 4.1.13+ #826 PREEMPT Fri Nov 13 20:13:22 GMT 2015 armv6l GNU/Linux
```

```
pi@raspberrypi:~ $ hostnamectl
   Static hostname: raspberrypi
         Icon name: computer
           Chassis: n/a
        Machine ID: 5e3a8d5cbaff427898fd4b9ec446e38e
           Boot ID: ce0bfb51f5f543feba087b927173aac1
  Operating System: Raspbian GNU/Linux 8 (jessie)
            Kernel: Linux 4.1.13+
      Architecture: arm
```

##### Enable SPI Interface
Run 

`sudo raspi-config` 

You should be greeted with something like this:
![alt text][configRpi]

[configRpi]: https://github.com/heliosmakerspace/accessctl/blob/master/docs/SetupRpi/raspi_config_start.PNG "Configuring RPI"

Go to 

`9    Advanced Options   Configure advanced settings`


I enabled:
 * A5 Device Tree
 * A6 Spi 
   * selected to start the driver by default on boot

The changes will require a reboot.



