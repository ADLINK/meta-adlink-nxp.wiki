# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card

```shell
$ sudo dd if=<image_name>.wic of=/dev/sd<X> status=progress
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- [LEC-IMX8MM](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX8MM/Images/Yocto/adlink-lec-imx8mm-2G_4G-yocto-scarthgap_V2_R1_240731.zip). The provided image is based on latest version (Yocto Scarthgap)
- This image made for I-Pi SMARC Carrier + LEC-IMX8MM Module.

## 2. Flashing the u-boot image to the SD card

```shell
$ sudo dd if=<u-boot_image>.bin of=/dev/sd<X> status=progress
$ sync
```
### 2.1 Download the latest pre-built u-boot image
- [LEC-IMX8MM](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX8MM/Images/BootLoader/adlink-lec-imx8mm-2G_4G-yocto-scarthgap_V2_R1_240731_UBoot.zip). The provided u-boot image is based on latest version (Yocto Scarthgap)
- This image made for I-Pi SMARC Carrier + LEC-IMX8MM Module.

## 3. DIP switch/Jumper configuration
It supports several boot devices on IPI Smarc carrier board .

  * For **I-PI SMARC carrier board:** selection of a specific boot device is defined by the switches , as follows:
    
    
    | boot device |  SW1   |   SW2   |   SW3   |   SW4   |
    | :---------- | :----: | :-----: | :-----: | :-----: |
    | Carrier SD Card | **OFF** | **ON** | **ON** | **OFF** |