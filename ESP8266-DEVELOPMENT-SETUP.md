####INSTALLING TOOLCHAIN AND SDK
---

#####UBUNTU

* Install dependencies

```
sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed git
```

* Clone below repo and build. This takes around one hour.
```
git clone --recursive https://github.com/kteza1/hng-switchboard.wiki.git
cd hng-switchboard/esp-open-sdk
make STANDALONE=n
```

* Add following line to your `.bashrc` to add toolchain dir to `PATH`. 
```
export PATH={path to your esp-open-sdk}/xtensa-lx106-elf/bin:$PATH
export ESP_INCLUDE={path to your esp-open-sdk}/sdk/include
export ESP_LIBS={path to your esp-open-sdk}/sdk/lib
```



####ACCESSING BOARD THROUGH SERIAL PORT
---

#####MAC OSX YOSEMITE 10.10.4

* Install [USB-Serial driver](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)

* `ls /dev/tty.*` -> Now check if a new device is visible after plugging nodemcu. This is your device of interest

* `screen /dev/tty.foo`

* For an IDE, you can use [ESPlorer](http://esp8266.ru/esplorer/)


#####LINUX UBUNTU 14.04

* No need to install any driver. Just follow steps 2 and 3 of mac osx section. ESPlorer seems to be not able to detect USB-Serial


#####WINDOWS 8

* To be updated