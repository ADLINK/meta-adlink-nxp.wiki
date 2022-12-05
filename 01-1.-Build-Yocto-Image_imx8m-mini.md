**1. Set up a build host environment:**

1.1 Recommended Hardware for the host

- Intel Core-i7 Processor (>= 4 cores)
- at least 8GB Memory
- at least 500GB Disk sapce
- Ubuntu **18.04 LTS 64bit** or later version for Yocto Project Build
- High speed network connectivity 

<br>

&nbsp;1.2 Essential host Packages are required to be installed on your host :

```Shell
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
 build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
 xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
 pylint3 xterm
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

   2.1 please create the working directory. we're creating "imx-yocto-bsp" .

```Shell
$ mkdir imx-yocto-bsp 
$ cd imx-yocto-bsp
```

   2.2 Start to download the source and build with the command below. 

**For hardknott**

```Shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b lec-imx-yocto-hardknott -m adlink-lec-imx8mm-yocto-hardknott_1v1.xml
$ repo sync
$ MACHINE=lec-imx8mm DISTRO=fsl-imx-wayland source adlink-imx-setup-release.sh -b <build_dir>
```

**Build the Image**

   2.3 Run the bitbake command to provoke the yocto image building process based on the different configuration you need:

​          For example, to make Yocto image with the multimedia layers

```shell
$ bitbake imx-image-multimedia
```

<br>

| Module name                                                  | Distro           | Yocto branch | bitbake command              |
| ------------------------------------------------------------ | ---------------- | ------------ | ---------------------------- |
| lec-imx8mm + wayland desktop (GUI) + weston graphics         | fsl-imx-wayland  | hardknott    | bitbake imx-image-full       |
| lec-imx8mm + wayland desktop (GUI) + weston graphics         | fsl-imx-wayland  | hardknott    | bitbake imx-image-multimedia |
| lec-imx8mm + console (CLI)                                   | fsl-imx-wayland  | hardknott    | bitbake core-image-minimal   |
| lec-imx8mm + xwayland desktop (GUI) + wayland graphics and X11 | fsl-imx-xwayland | hardknott    | bitbake imx-image-full       |
| lec-imx8mm + xwayland desktop (GUI) + wayland graphics and X11 | fsl-imx-xwayland | hardknott    | bitbake imx-image-multimedia |



​    2.4 After the build is complete, disk images will be located at work-dir/build-dir/tmp/deploy/image/lec-imx8mp/

**Image is generated as wic.bz2, use below command to unzip**

```
$ bunzip2 -dk -f <image_name>.wic.bz2
```



 **3. Next action to deploy the image**
  * **To SD Card**
      * [LEC-IMX8MP Module](02.-How-to-install-Yocto-Image-into-SD-Card#lec-imx8m-plus-supported)
  * **To eMMC**
    * [LEC-IMX8MP Module](03.-How-to-install-Yocto-Image-into-eMMC)

 
