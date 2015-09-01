####INSTALLING TOOLCHAIN AND SDK
---

#####UBUNTU

* Install dependencies

```
sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed git
```

* Clone below repo and build. This takes around one hour.
```
git clone --recursive https://github.com/kteza1/hng-switchboard.git
cd hng-switchboard/esp-open-sdk
make STANDALONE=n
```
* `sudo su`

* Add following lines to your `.bashrc`. 
```
export ESP_OPEN_SDK={path to your 'esp-open-sdk' folder}

export ESP_TOOLS=$ESP_OPEN_SDK/xtensa-lx106-elf/bin
export ESP_INCLUDE=$ESP_OPEN_SDK/sdk/include
export ESP_LIBS=$ESP_OPEN_SDK/sdk/lib

export PATH=$PATH:$ESP_TOOLS
```

* Test if everything is working fine. cd to `hng-switchboard/examples/blinky`
```
make
sudo make flash  #Hold and release boot/IO button. Make sure the exports are working with sudo as well.
```

####INSTALLING SMING
---
* Clone this repository
```
git clone --recursive https://github.com/kteza1/hng-switchboard.git
```
* Setup prebuilt `esp-open-sdk`
```
cd ~/
curl -L -O https://bintray.com/artifact/download/kireevco/generic/esp-open-sdk-1.2-macos-x86_64.tar.gz
sudo mkdir -p /opt/esp-open-sdk
sudo tar -zxf esp-open-sdk-1.2-macos-x86_64.tar.gz -C /opt/esp-open-sdk
sudo chmod -R 775 /opt/esp-open-sdk
```
* Setup `spiffy`
```
cd spiffy
mkdir build
make
sudo cp build/spiffy /usr/bin/
sudo chmod ugo+x /usr/bin/spiffy
```

* Test an example in `Sming` with `make flash`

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