[Table of Contents](https://github.com/linux-3ds/linux/wiki/Table-of-Contents)

# How to build (kernel)

TODO: dependencies
TODO: how to fetch initrd

```sh
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) nintendo3ds_defconfig
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc)
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) ctr.dtb
```

# Put on SD Card

Place `arch/arm/boot/zImage` and `arch/arm/boot/dts/ctr.dtb` on the sdcard under `linux/`

example:

```sh
$ cp arch/arm/boot/zImage /media/nick/6332-3234/linux/zImage
$ cp arch/arm/boot/dts/ctr.dtb /media/nick/6332-3234/linux/.
```