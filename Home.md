[Table of Contents](https://github.com/linux-3ds/arm9linuxfw/wiki/Table-of-Contents)

# How to build (kernel)

TODO: dependencies
TODO: how to fetch initrd

```sh
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) nintendo3ds_defconfig
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc)
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) nintendo3ds_ctr.dtb
```

# Put on SD Card

Place `arch/arm/boot/zImage` on the sdcard under `linux/`

example:

```sh
$ cp arch/arm/boot/zImage /media/nick/6332-3234/linux/zImage
```