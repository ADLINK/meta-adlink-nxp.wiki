# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card

```shell
$ sudo dd if=<image_name>.wic of=/dev/sd<X> status=progress
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- [LEC-IMX8MM](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8MM/LEC-iMX8MM_ARM_NXP_iMX8M-Mini_1V8.0.0/LEC-iMX8MM_ARM_NXP_iMX8M-Mini_1V8.0.0.zip) <br/>

## 2. Flashing the u-boot image to the SD card

```shell
$ sudo dd if=<u-boot_image>.bin of=/dev/sd<X> status=progress
$ sync
```
### 2.1 Download the latest pre-built u-boot image
- [LEC-IMX8MM](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8MM/LEC-iMX8MM_ARM_NXP_iMX8M-Mini_1V8.0.0/u-boot.rar)<br/>

## 3. DIP switch/Jumper configuration
(Under construction)