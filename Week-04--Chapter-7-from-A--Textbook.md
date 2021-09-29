# Storage Methods
## Contiguous Allocation
Used by the basic file system to place file blocks onto the physical medium. Contiguous allocation requires a files maximum size to be set when the file is created and the file cannot get bigger. The file allocation table stores that files starting block and length.

## Linked-List Allocation
Each file block is linked to a pointer towards the next block EX. MS-DOS file system.
