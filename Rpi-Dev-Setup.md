####Getting it to work with MFRC522 - what worked for me (@Alex-II) 

##### References
Slightly modified instructiosn from here: http://helloraspberrypi.blogspot.ca/2015/10/raspberry-pi-2-mfrc522-python-to-read.html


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

###### Verify SPI interfaces
We should see something like this:
```
pi@raspberrypi:~ $ ls /dev/spidev0.*
/dev/spidev0.0  /dev/spidev0.1
```

##### Install python-dev
`sudo apt-get install python-dev`

##### Install SPI-Py

```
 git clone https://github.com/lthiery/SPI-Py.git
 cd SPI-Py
 sudo python setup.py install
```

_(if the git repo isn't avaible or is somehow broken, a working version is here: https://github.com/heliosmakerspace/accessctl/tree/master/installation/SPI-Py - you still need to run `sudo python setup.py install`)_

##### Install BCM2835 C lib
```
tar zxvf bcm2835-1.xx.tar.gz
cd bcm2835-1.xx
./configure
make
sudo make check
sudo make install
```

Reboot the Rpi

_(if the lib isn't available, there's a working version here: https://github.com/heliosmakerspace/accessctl/tree/master/installation/bcm2835)_



##### Potential naming conflict with 'import spi'
We want to use the spi module mentioned in _Install SPI-Py_.
However, if we have a `import spi` , Python might load the wrong module.

In my case, because I toyed around with other SPI modules, Python was actually trying to load the wrong module.

It was loading the undesired:

 `/usr/local/lib/python2.7/dist-packages/spi/` 

instead of loading the wanted:

 `/usr/local/lib/python2.7/dist-packages/spi.so`

Quick and dirty way to find which module it's loading, add this beneath the spi import:
```
import spi
import inspect
print inspect.getfile(spi)
```




 
