## Memory Management Summary
### Basic Memory Management
\*kind of hard to take notes on the two papers because a lot of the information is already simplified\*


**Partitioning**: Partitioning is splitting memory into multiple sections it allows the system to multiprogram and multitask. There can be either variable or fixed partitions
> * Fixed Partitioning: the physical memory is divided into partitions and then a process will be assigned to them
> * Variable Partitioning: handles the problem of internal fragmentation found in fixed partitioning by allowing the size of the partitions to be changed after they are created

**Virtual Memory**: makes an application believe that it has working memory while they actually do not and there is a possibility of overflow on to disk storage. The operating system and the CPU co-manage virtual memory responsibility

**Paging**: Physical memory is split into page frames and the program is split into pages. 


### Memory management requirements
Relocation: programs that are not in a fixed point in memory but are in different areas

Protection: all process should be protected against issues created by other processes, intentionally and accidentally. All memory needs to be checked to make sure they only reference memory for that specific process

Sharing: Protection mechanisms need to be able to allows other processes to access that same memory.

Contiguous Organization: Organizing programs into sequential modules that cannot be modified and that contain potentially modified data.

Non-contiguous Organization: Computer memory organized into multiple locations separated by need vs. available space.

### Segmentation
A common way to attain memory protection. A value that identifies a segment and offset are included a instruction operand. \*hard to rewrite\*


## Process Management Summary
### The Concept of Process
there are multiple ways to explain the concept of process. Those ways include: 
* an instance of program in execution

* an asynchronous activity

* unit of work individually schedulable by an operation system

and many other ways. A process is a program that executes or carries out. 

### Process Management

OS assists hardware performing functions. It keeps track of all current processes and assigns system resources to them based on policies targeted towards meeting performance objectives. A single processor can be shared with multiple processes a with scheduled algorithm to help determine when to stop working on one processes and when to move to another.

Process management functions for the OS include; Process creation, termination of the process, controlling the progress of the process, process scheduling, dispatching, interrupt/exceptional handling and many more. Processes go through one of 5 states

* **Executing**: the process is currently running and has control of the CPU

* **Waiting**: the process is not able to run and has to wait until the CPU is available

* **Blocked**: the process is waiting on I/O to arrive or to be sent

* **Suspended**: the process is able to run but the OS has put it on the sidelines

* **Ready**: the process is in the memory and will carry out given CPU time


### Implementation of Process