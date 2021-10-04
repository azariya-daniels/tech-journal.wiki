# Storage Methods
## Contiguous Allocation
Used by the basic file system to place file blocks onto the physical medium. Contiguous allocation requires a files maximum size to be set when the file is created and the file cannot get bigger. The file allocation table stores that files starting block and length.


## Linked-List Allocation
Each file block is linked to a pointer towards the next block (EX. MS-DOS file system). Uses FAT to carry out linked-list files. 
> A file header points to the table entry of the first file block, and the content of the file block contains the table entry number of the next block. A special marker is used to indicate the end of a file

One positive of linked list is that files can grow with incremental placement of blocks, though sequential access may have trouble because the blocks may not be adjacent. A negative is that the missing pointer can open up the possibility of loss of the file that has remained.


## Segment-Based Allocation
This method uses a segment table to move multiple areas of contiguous blocks. The file header points to begin-block and end-block on the table. It is flexible enough to break break the allocation into multiple contiguous disk regions while it also allows the allocation to reduce disk seek time. In more extreme cases segment-allocation will need a more advanced table to locate contiguous blocks.

## Indexed Allocation
     "Indexed allocation uses an index to directly track the file block locations." 
After the users decides on a maximum file size, the file system assigns a header with a lineup of pointer large enough to cover all file blocks. A file blocks could be scattered around the disk so a file system needs to have extra mechanisms to make sure that the disk blocks are put together for better performance.

## Multilevel Indexed Allocation
With multilevel indexed allocation certain entries point to index blocks instead of data blocks. 
> The file header hold 15 index pointers;
> The first 12 go to data blocks,
> the 13th pointer points to a single indirect block that contains 1,024 additional pointers to data
> blocks
> the 14th pointer in the file header points to a double indirect block that has 1,024 pointer to single 
> indirect blocks. The 15th pointer points to a tripe indirect block, that contains 1,024 pointers to 
> double indirect blocks

Optimized for small and large files. The smaller files can be accessed through the first 12 pointers but larger files grow with the placement of index blocks. 

:grey_exclamation: using a data block under a triple indirect block requires three different disk accesses; one for the triple indirect block, one for the double indirect block and a final for the single indirect block. The number of pointers given by the data round off the largest file size.


**Inverted allocation** hashes the file block content to a disk block location to move it. As a result, different blocks with the same content (empty blocks) are able to share the same disk block as storage.


***

# Chapter 7 Overview

## Storage Devices Overview
Storage devices are used to store data through multiple mediums, one main one being magnetic drives which can be hard drives. Data is also commonly stored "in the cloud" which uses the internet. Another common method used to store data is cloud storage which is used by mobile devices, they back up the data on the devices and have redundant hard drives in their servers.

## Hard Drive Overview
An extremely common method for storing data. They have more space for data than flash drives and can transport data faster than a tape drive since they are commonly updated in computers they tend to have a wide variety of technical issues that include understanding the subsystem and OS and knowing how to configure and trouble shoot one. They can come in multiple sizes depending on your machine. 

> **Magnetic Hard Drive Geometry**
Original mechanical hard drives are magnetic ones. They have multiple metal surfaces that are called platters and each one holds data on the front and the back. The platters have red and write heads that are sued to write the data via electromagnetism. The read/write head is given a charge that creates a magnetic field and the platters magnetic particles become affected and allow 1's and 0's to be induced onto the drive. 

magnetic hard drives usually have two motors one that turns the platter and one to move the read and write heads. The Hard drives spins at different rates which are called revolutions per minute. The faster the RPM the faster the transfer rate and the more expensive. A head crash will happen if a read/write head touches a platter and can lead to damage on the platter or the head which will corrupt the data. Since mechanical hard drives fail the MTBF (mean time before failures)  is important to understand as well as, backing up your data. Magnetic hard drives have cylinders on them called tracks they are numbered starting from the outside and going in. Each on is separated to sectors divided into smaller ones, usually each sectors holds 512 bytes.

## SSD Overview
SSD's us DRAM or nonvolatile (data that can be retained) flash memory. SSD's are good because they do not feature moving parts which is a main reason of drive failure. Since SSD's use flash memory they are quiet and secure. SSD's are usually used in these industries

1. Medical
2. IT
3. Industrial
4. Automotive

