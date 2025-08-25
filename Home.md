# Create SD Card Steps

## 1. Preparing the SD Card

Insert the SD Card in your Linux host machine.  

>[!Note]  
An SD/MMC card reader, such as a USB card reader, is required. It is used to transfer the bootloader and kernel images to initialize the partition table and copy the root file system and minimum 8 GB SD/MMC Card is required.  

To identify the _list block devices_ assigned to the SD/MMC card, carry out the following command:  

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

>[!Important] 
After creating the partitions, remove the SD card from your computer and reinsert it to verify that the partitions were created successfully. Then, follow the steps below to copy the images.

  




