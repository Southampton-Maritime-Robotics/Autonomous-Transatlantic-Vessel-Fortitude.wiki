Welcome to the Autonomous-Transatlantic-Vessel-Fortitude wiki!

# BBB & ROS Up and Running

by Carlos Losada de la Lastra ([carlosloslas](https://github.com/carlosloslas))

For various reasons the 2015-16 edition of the Fortitude ASV has had to reinstall all re required software components in a new and fresh Beaglebone Black. This Wiki entry will outline the steps taken. 

The team needs to be able to read voltage and current drawn by the various components within the circuit of the ASV. This is crucial in order to quantify the improvements in resistance of the vessel once the new strut fairings and rudders have been installed.

The aim of this wiki page is to publish the steps needed to have ROS running on Ubuntu with the ability to read the voltages and currents using the INA169 from ardafruit. The reading will be done using the BBB's Ain pins and the [adafruit library](https://github.com/adafruit/adafruit-beaglebone-io-python). The library can only be called from, as per today, the `root` user adding a bit of complexity to the process.

A few notes/assumptions within what I am about to do:

1. I will be carrying all the work from a Ubuntu virtual machine. The virtualmachine is running from VirtualBox, which I run on my Mac. The info on my Ubuntu is shown bellow:

    ```
    $ lsb_release -a
    No LSB modules are available.
    Distributor ID:	Ubuntu
    Description:	Ubuntu 14.04.3 LTS
    Release:	        14.04
    Codename:	        trusty
    ```

2. The BBB I am using is a *revision c* manufactured by *element 14*. This wiki is being written as I go through this and have just open the BBB. So any pre-installed software will be of default to this revision of the BBB.

**Now, lets get going with the actual subject:**

(

If you fancy a bit of tinkering I would recommend accessing the BBB as it is, both to gain practice and to see what it ships as its default software. If you don't fancy it, jut keep on reading and perhaps skips this.

BBB ships default with *Debian GNU/Linux 7*. The first time you can simply:

    $ ssh root@192.168.7.2

And you will be prompted with the following:

    Debian GNU/Linux 7
    
    BeagleBoard.org Debian Image 2015-03-01
    
    Support/FAQ: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian
    
    default username:password is [debian:temppwd]

I encourage you to fiddle around with the system and better understand the Debian OS by reading from all the endless bogs and forums out in the web. 
)

### Installing Ubuntu into the BBB

(Inintially written by [Gilberto Besana](https://github.com/gilbertobesana) and some details added by C.Losada)

Installation of Ubuntu on the BBB was performed in the following steps:



1. The Ubuntu image was downloaded on the computer from this link: https://rcn-ee.com/rootfs/2016-01-14/elinux/ubuntu-xenial-console-armhf-2016-01-14.tar.xz
2. This image is then flashed in the micro-sd card from the computer. This can be done via any OS (Mac, Linux or Windows).
3. The micro-sd is then inserted in the BBB in its appropriate slot.
4. The user-boot button, on the BBB, needs to be pressed down before powering the BBB. Once power is given the 4 LED lights next to the Ethernet port will start to flash. The process is completed once all 4 LED lights will stay lit at the same time. The process should require 5-10 minutes and once this is completed the OS should be appropriately flashed in the eMMC. 
5. The BBB will need to be restarted twice. On the first restart the BB will complete the installation and will be seen by the host computer. On the second one the host computer will be able to recognize the BBB and successfully connect to the BBB.

To provide internet connection through the USB the following commands are given:

1. From the Ubuntu terminal:
    ```                   
    sudo iptables -A POSTROUTING -t nat -j MASQUERADE
    sudo echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward > /dev/null
    ```                   

2. On the BBB:

    ```                   
    /sbin/route add default gw 192.168.7.1
    echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    ```

### Installing ROS

The ROS environment website can be found [here](http://www.ros.org). ROS Indigo was chosen in order to achieve the most up-to-date and stable distribution. From all the ROS Indigo versions the bare-bone version was chosen in order to keep space used within the internal storage of the BBB to minimumn. The installation of ROS Indigo was carried out following [this](http://wiki.ros.org/indigo/Installation/Ubuntu) guide.


    
1. The kernel version needs to be checked. If this is above version 3.8 it needs to be downgraded, following this command:
    ```                   
    apt-get update && apt-get install linux-image-3.8.13-bone70
    reboot
    ```                   

    
2. The following github page shows the rest of the steps to install PyBBIO: 
    https://github.com/graycatlabs/PyBBIO/wiki/Installing-PyBBIO

3. In order to install Adafruit BBIO library follow:
https://learn.adafruit.com/setting-up-io-python-library-on-beaglebone-black/installation-on-ubuntu

4. Finally ROS can be installed following:
https://github.com/ggallin08/crwucutter_core_bbb/wiki/Installation
    