[Table of Contents](https://github.com/linux-3ds/arm9linuxfw/wiki/Table-of-Contents)

# How to build (kernel)

TODO: dependencies

```sh
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) nintendo3ds_defconfig
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc)
$ ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- make -j$(nproc) nintendo3ds_ctr.dtb
```

TODO: how to fetch initrd