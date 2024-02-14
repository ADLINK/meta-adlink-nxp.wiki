# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card

```shell
$ sudo dd if=<image_name>.wic of=/dev/sd<X> status=progress
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- LEC-IMX6R2<br/>
  - Quad/Dual SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-1GQ.sdcard) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-2GQ.sdcard) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-4GQP.sdcard)<br/> 
  - Solo/Dual Lite SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-1GS.sdcard) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-2GS.sdcard)<br/>

## 2. Flashing the u-boot image to the SD card

```shell
$ sudo dd if=<u-boot_image>.bin of=/dev/sd<X> status=progress
$ sync
```
### 2.1 Download the latest pre-built u-boot image
- LEC-IMX6R2<br/>
  - Quad/Dual SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-1G_8.imx) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-2G_8.imx) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-4G_8.imx)<br/> 
  - Solo/Dual Lite SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6s-1G_8.imx) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6s-2G_8.imx)<br/>

## 3. DIP switch/Jumper configuration
It supports several boot devices on **LEC-BASE 2.0** and **LEC BASE R1** carrier board . 

  * For **LEC-BASE 2.0 carrier board:** selection of a specific boot device is defined by the switches (**SW39**), as follows:
    
    
    | boot device |  SW1   |   SW2   |   SW3   |   SW4   |
    | :---------- | :----: | :-----: | :-----: | :-----: |
    | Carrier SD Card | **OFF** | **ON** | **ON** | **OFF** |

  * For **LEC BASE R1 carrier board**: selection of a specific boot device is defined by the Jumpers (**JP16, JP17, JP18, JP19** ), as follows:

    ![lec_base_carrier_sd_boot](Flashing-Yocto-on-SD-Card-for-LEC-IMX6R2.assets/lec_base_carrier_sd_boot.png)
        

then, power on your target device and the booting message will be present from the UART console or HDMI display