
# 1. Host System Requirements
>Ensuring the git installed in host machine
```bash
sudo apt-get install git
```
>Create work directory
```bash
mkdir -p calixto_workdir && cd calixto_workdir  
```
>Clone Prebuild binaries from repository
```bash
git clone https://github.com/Novice-calixto/Debian-Test.git
```
```bash
cd Debian-Test
```


# 2. SD Card Setup

>[!important]
Go to below link for SD Card setup. Follow step 1 and step 1.1. Afterwards, continue here


[meta-calixto-nxp](https://github.com/eaglelinuxplatform/meta-calixto-nxp/wiki/Create-SD-Card-Steps)


<!-- ## 1. Preparing the SD Card

Insert the SD Card in your Linux host machine.  

>[!Note]  
An SD/MMC card reader, such as a USB card reader, is required. It is used to transfer the bootloader and kernel images to initialize the partition table and copy the root file system and minimum 4 GB SD/MMC Card is required.  

To identify the _list block devices_ assigned to the SD/MMC card, carry out the following command:  

```bash
cd 
```
```bash
lsblk
```
>The example, the device node assigned is /dev/sdb (a block is 1024 Bytes).

>[!Note] 
Make sure that the device node is correct for the SD/MMC card. Otherwise, it may damage your operating system or data on your computer.





## **1.1 Partitioning the SD/MMC card**
>Start by running fdisk with root permissions. We are using sdx here as an example.

```bash
sudo fdisk /dev/sdx
```
>Type the following parameters (each followed by <ENTER>):

```bash
p		- [Lists the current partitions.]   

d 		- [To delete existing partitions. Repeat this until no unnecessary partitions are reported by the 'p' command to start fresh.]   

n 	        - [Create a new partition.]  

p 		- [Create a primary partition - use for both partitions.]   

1 		- [The first partition.]  

20480           - [Starting at offset sector.]         

1024000         - [Ending position of the first partition to be used for the boot images.]
 
p               - [To check the partitions.]
           
n

p

2

1228800         - [Starting at offset sector, which leaves enough space for the kernel, the bootloader and its configuration data] <enter> [using the default value will create a partition that extends to the last sector of the media.]
    
p 	        - [To check the partitions.]	  

w 	        - [This writes the partition table to the media and fdisk exits.]
```
-->

>For keeping DTB and Kernel image we need a fat partition Format partition 1 on the card as VFAT with this command:

```bash 
sudo mkfs.vfat -n "boot" /dev/sdx1
```
>The file system format ext3 or ext4 is a good option for the removable media due to the built-in journaling
```bash
sudo mkfs.ext3 -L "rootfs" /dev/sdx2
```
Or
```bash
sudo mkfs.ext4 -L "rootfs" /dev/sdx2
```
>[!Important] 
After creating the partitions, remove the SD card from your computer and reinsert it to verify that the partitions were created successfully. Then, follow the steps below to copy the images.

> Now check whether the SD card partitions are mounted. If they are not mounted, repeat the previous steps to mount them.



  
## **1.2 Copying the Kernel image and DTB file**



| Target-Image| Target |
|----------|----------|
| imx93-versa_1GB   |IMX93 VERSA-SOM, 1GB RAM  |
| imx93-versa_2GB   |IMX93 VERSA-SOM, 2GB RAM  |

 
>Copy the Image and *.dtb files in the _Target-Image_ folder to the _boot_ partition of SD card by using cp command. The device tree names should match the one used by the variable specified by U-Boot. 

>Go to created directory _calixto_workdir_  and give the below commands in there.
```bash
cp calixto_workdir/Debian-Test/{Target-Image}/Image /media/user/boot
```

```bash
cp calixto_workdir/Debian-Test/{Target-Image}/imx93-calixto-versa.dtb /media/user/boot
```
>Unmount the partition with this command:
```bash 
sudo umount /media/user/boot
```


## **1.3 Copying the root file system (rootfs)**


>[!important]
>**Download the required Debian Filesystem**
```bash
<LINK OF THE DRIVE>
```

>Extract the Debian.tar package and copies them into the mounted root filesystem of SD Card


```bash
cd /home/user/Downloads
```

```bash
tar xvf debian.tar -C /media/user/rootfs
```
>[!Note]
>If the above command fails, try the following alternative given below:
```bash
sudo tar xvf debian.tar -C /media/user/rootfs
```

```bash
sync
```

```bash
sudo umount /media/user/rootfs
```

>[!Note]
Copying the file system takes several minutes depending on the size of your rootfs.







## **1.4 Copying a bootloader image**
>Execute the following command to copy the U-Boot image to the SD/MMC card.

>Go to previously created directory _calixto_workdir_ .
```bash
cd Debian-Test/{Target-Image}
```
<!--
>[!Note]
>For U-Boot, the target images may have different bootloader names.  
> Always check the exact bootloader file name for your target image and use that name in the bootloader command.
-->

```bash
 sudo dd if=board.bin of=/dev/sdx bs=1k seek=32 conv=fsync
```




# 3. Board power up and Booting
>**Insert SD card on SD card connector and connect 12V DC power supply to J1 connector**

>Use serial converter

Login Details - Serial
| username | password |
|----------|----------|
| calixto_admin    | calixto123  |


| Parameter | Value |
|----------|----------|
| Baud rate   | 115200 |
| Data bits   | 8 |
| Parity   | None |
| Stop bits   | 1 |


# 4. Customizing the OS
>Modify the Linux kernel by following the instructions in the Linux wiki


[calixto-nxp-linux](https://github.com/eaglelinuxplatform/calixto-nxp-linux/wiki)


>Copy the Kernel image to SD Card
```bash
cp calixto_workdir/calixto-nxp-linux/arch/arm64/boot/Image /media/${USER}/boot/
```
>Copy the appropriate dtb file to SD Card

```bash
cp calixto_workdir/calixto-nxp-linux/arch/arm64/boot/dts/freescale/{KERNL-SRC-DTB} /media/${USER}/boot/{TARGET-DTB}
```
| KERNL-SRC-DTB | TARGET-DTB |
|----------|----------|
| imx93-calixto-versa_1GB_NPU.dtb    | imx93-calixto-versa.dtb  |
| imx93-calixto-versa_2GB_NPU.dtb    | imx93-calixto-versa.dtb  |
| imx93-calixto-versa_512MB.dtb    | imx93-calixto-versa.dtb  |
| imx93-calixto-versa_256MB.dtb    | imx93-calixto-versa.dtb  |


>Install Kernel modules
```bash
$ make modules_install INSTALL_MOD_PATH=/media/{USER}/rootfs             #USER -- user name of the host machine
```

```bash
sync
```
```bash
umount /media/{USER}/boot
```
```bash
umount /media/{USER}/rootfs
```
