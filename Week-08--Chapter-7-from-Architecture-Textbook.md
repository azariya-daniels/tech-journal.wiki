## Architecture Textbook

### **7.1**

 we don't really have a direct use for CPUs and memory, we mostly interact with them through input/output devices. Input/output devices transfer control and status information with the host. 

     I/O Can be used as a noun and an adjective

### **7.2** 

The “slower” a computer is the greater impact it can have on productivity and the problem usually lies in how the system deals with input and output. If an input output system is functioning poorly it could affect the entire system. 

Since virtual memory allows systems to page memory blocks to disk, it is able to make more room for processes for main memory. If the disk system is slow and not working right, process execution will slow resulting in CPU backlogs and disk queues. The best way to fix this is to give the system more resources: buy more storage, a faster processor or you could limit the amount of processes running at the same time.


Serial Transmission: data-bit flows, in two different directions, from one computer to another. One bit flows in one clock, processes 8 bits are transferred at time  with a start and stop bit. 

Parallel Transmission: multiple bits flow together at the same time from one computer to another. Transmits the bits faster than serial transmission. Commonly used for short distances.

## Guided Question

Pick an I/O device (keyboard, scanner, USB thumb drive, etc.). Describe what I/O control method would be best for the device, and whether it should use character or block I/O.
* For keyboards, programmed control method would be the best for keyboards because it continually checks for input and it should use character I/O because it reads character by character

Based on the "Difference between Serial and Parallel Transmission" table in the web link, give an example of an I/O scenario where serial transmission would be better than parallel transmission. Justify your answer.
* Serial transmission should be used over parallel when you don’t have much money and when you are doing something over a long distance
