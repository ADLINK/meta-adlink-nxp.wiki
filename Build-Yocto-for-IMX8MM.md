**1. Set up a build host environment:**

1.1 Recommended Hardware for the host

- Intel Core-i7 Processor (>= 4 cores)
- at least 8GB of Memory
- at least 500GB Disk sapce
- Ubuntu **20.04 LTS 64bit** or later version for Yocto Project Build
- High-speed network connectivity 

<br>

&nbsp;1.2 Essential host Packages are required to be installed on your host :

```Shell
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm zstd liblz4-tool curl git python-is-python3
```

**Note:**

   Please **Don't** use the root account to build Yocto. it might cause unpredictable errors. 

<br>

&nbsp;&nbsp;1.3 **"Google repo"** packages is required to be installed on your host :

```Shell
$ mkdir ~/bin (this step may not be needed if the bin folder already exists)
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ export PATH=${PATH}:~/bin
```

  1.4 Before star to build the source, please make sure that git is set up properly with the commands below:

  ```Shell
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
$ git config --list
  ```

<br>

  **2. Fetch the source from the git location as below:**

   2.1 please create the working directory. we're creating "imx8mm-yocto-bsp" .

```Shell
$ mkdir imx8mm-yocto-bsp 
$ cd imx8mm-yocto-bsp
```

   2.2 Start to download the source and build with the command below. 

   2.2.1 Only build u-boot with the following commands. Please ignore this if you want to build the complete image.

```Shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b lec-imx-yocto-kirkstone -m adlink-lec-imx8mm-yocto-kirkstone_1v0.xml
$ repo sync
$ MACHINE=lec-imx8mm DISTRO=fsl-imx-wayland source adlink-imx-setup-release.sh -b <build_dir>
$ bitbake u-boot-imx
```

   2.2.2 Build u-boot, kernel and rootfs with the following commands:

```Shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b lec-imx-yocto-kirkstone -m adlink-lec-imx8mm-yocto-kirkstone_1v0.xml
$ repo sync
$ MACHINE=lec-imx8mm DISTRO=fsl-imx-wayland source adlink-imx-setup-release.sh -b <build_dir>
$ bitbake core-image-weston
```

  2.3 Required Setting in conf/local.conf

```Shell
$ vi <build_dir>/conf/local.conf

# sets the DDR3L DRAM size, available options are: DDR3L_1GB, DDR3L_2GB, DDR3L_4GB, DDR3L_4GB_MT
UBOOT_EXTRA_CONFIGS = "DDR3L_2GB"

```

  2.4 Image is generated as core-image-weston-xxx.wic.bz2 in <build_dr>/tmp/deploy/images/lec-imx8m/, use below command to unzip 

```Shell
$ bunzip2 -dk -f core-image-weston-xxx.wic.bz2
```

<br>

 **3. Next action to deploy the image**
  * **To SD Card**
      * [LEC-IMX8M Module](02.-How-to-install-Yocto-Image-into-SD-Card#lec-imx8m-supported)
  * **To eMMC**
    * [LEC-IMX8M Module](03.-How-to-install-Yocto-Image-into-eMMC)

 