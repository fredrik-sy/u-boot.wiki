## Compiling Kernel
```
sudo apt-get install bc bison crossbuild-essential-armel flex libncurses-dev libssl-dev
cd u-boot
ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make distclean
ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make <board>_defconfig
ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make
```

## UART Booting
```
sudo tools/kwboot -b u-boot.kwb -t -B 115200 /dev/ttyUSB0
```
