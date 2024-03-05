# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card

```shell
$ sudo dd if=<image_name>.wic of=/dev/sd<X> status=progress
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- LEC-IMX8M [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/LEC-iMX8M_Yocto_Zeus_BSP_3v1/core-image-weston-lec-imx8m_1G.zip) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/LEC-iMX8M_Yocto_Zeus_BSP_3v1/core-image-weston-lec-imx8m_2G.zip) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/LEC-iMX8M_Yocto_Zeus_BSP_3v1/core-image-weston-lec-imx8m_4G.zip)<br/>

## 2. Flashing the u-boot image to the SD card

```shell
$ sudo dd if=<u-boot_image>.bin of=/dev/sd<X> status=progress
$ sync
```
### 2.1 Download the latest pre-built u-boot image
- LEC-IMX8M [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/u-boot/flash_1GB_3v5.bin) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/u-boot/flash_2GB_3v5.bin) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX8M/Images/Yocto/u-boot/flash_4GB_3v5.bin)<br/>

## 3. DIP switch/Jumper configuration
It supports several boot devices on IPI Smarc carrier board .

  * For **IPI SMARC carrier board:** selection of a specific boot device is defined by the switches , as follows:
    
    
    | boot device |  SW1   |   SW2   |   SW3   |   SW4   |
    | :---------- | :----: | :-----: | :-----: | :-----: |
    | Carrier SD Card | **OFF** | **ON** | **ON** | **OFF** |