# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card

```shell
$ sudo dd if=<image_name>.wic of=/dev/sd<X> status=progress
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- LEC-IMX8M [1G]() | [2G]() | [4G]()<br/>

## 2. Flashing the u-boot image to the SD card

```shell
$ sudo dd if=<u-boot_image>.bin of=/dev/sd<X> status=progress
$ sync
```
### 2.1 Download the latest pre-built u-boot image
- LEC-IMX8M [1G]() | [2G]() | [4G]()<br/>

## 3. DIP switch/Jumper configuration
(Under construction)