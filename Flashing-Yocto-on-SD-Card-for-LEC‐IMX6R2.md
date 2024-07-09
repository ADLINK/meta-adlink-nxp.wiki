# Linux Host

## 1. Flashing the image(u-boot + kernel + rootfs) to the SD card
Below command to add u-boot to image you built from GitHub
```shell
   $ sudo dd conv=notrunc if=<Path to u-boot binary> of=core-image-weston-imx6-lec-imx6-2-*.sdcard bs=512 seek=2
   $ sync
```
Below command to flash the image (u-boot + kernel + rootfs) to SD Card  
```shell
$ sudo dd if=core-image-weston-imx6-*.sdcard of=/dev/sdX bs=64M
$ sync
```
### 1.1 Download the latest pre-built Yocto image
- LEC-IMX6R2<br/>
  - Quad/Dual SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-1GQ.sdcard) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-2GQ.sdcard) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-4GQP.sdcard)<br/> 
  - Solo/Dual Lite SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-1GS.sdcard) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/development/LEC-iMX6R2/Yocto_Release/LEC-iMX6R2_yocto_zeus_BSP_2v1/core-image-weston-imx6r2-lec-imx6-2-2GS.sdcard)<br/>


### 1.2 Download the latest pre-built u-boot image
- LEC-IMX6R2<br/>
  - Quad/Dual SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-1G_8.imx) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-2G_8.imx) | [4G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6q-4G_8.imx)<br/> 
  - Solo/Dual Lite SoC [1G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6s-1G_8.imx) | [2G](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-iMX6R2/u-boot%20binary/u-boot_LEC-iMX6s-2G_8.imx)<br/>


1. Insert SD Card into your host machine and power on your target device to boot from SD card. Make sure boot switch setting is set for carrier SD card

2. Please boot to u-boot stage and configure the booting setting with the below command:

   ```shell
   U-Boot> setenv boot_sd LOAD=\'ext2load mmc 1:2\'\; BOOTARGS=\'mmcblk1p2 ro\'\; run boot
   U-Boot> saveenv
   U-Boot> reset
   ```

## 3. DIP switch/Jumper configuration
It supports several boot devices on **LEC-BASE 2.0** and **LEC BASE R1** carrier board . 

  * For **LEC-BASE 2.0 carrier board:** selection of a specific boot device is defined by the switches (**SW39**), as follows:
    
    
    | boot device |  SW1   |   SW2   |   SW3   |   SW4   |
    | :---------- | :----: | :-----: | :-----: | :-----: |
    | Carrier SD Card | **OFF** | **ON** | **ON** | **OFF** |

  * For **LEC BASE R1 carrier board**: selection of a specific boot device is defined by the Jumpers (**JP16, JP17, JP18, JP19** ), as follows:

    ![lec_base_carrier_sd_boot](Flashing-Yocto-on-SD-Card-for-LEC-IMX6R2.assets/lec_base_carrier_sd_boot.png)
        

then, power on your target device and the booting message will be present from the UART console or HDMI display