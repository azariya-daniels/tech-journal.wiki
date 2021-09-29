# Storage Methods
## Contiguous Allocation
Used by the basic file system to place file blocks onto the physical medium. Contiguous allocation requires a files maximum size to be set when the file is created and the file cannot get bigger. The file allocation table stores that files starting block and length.

## Linked-List Allocation
Each file block is linked to a pointer towards the next block (EX. MS-DOS file system). Uses FAT to carry out linked-list files. 
> A file header points to the table entry of the first file block, and the content of the file block contains the table entry number of the next block. A special marker is used to indicate the end of a file

One positive of linked list is that files can grow with incremental placement of blocks, though sequential access may have trouble because the blocks may not be adjacent. A negative is that the missing pointer can open up the possibility of loss of the file that has remained.