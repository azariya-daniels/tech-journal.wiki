## Processor Overview
Processor: the central electronic chip that determines a computers power (32 or 64 bit) also known as the CPU
* executes instructions
* performs calculations
* coordinates I/O operations

      * Major CPU manufacturers: Intel, NVIDIA, AMD

### Processor Basics
Processors can have varying speeds that are measured in Gigahertz(GHz). Hertz is measured in cycles per second and one hertz equals one cycle per second. 1 gigahertz is 1 billion cycles per second.

**Buses**
Processors operate with 2 numbers - 1 and 0, and to move the 1s and 0s across the motherboard there are lines called a bus. Internal data buses are made up of 16 different lines. To communicate with outside devices the CPU uses an external data bus.

**ALUs**
Arithmetic logic unit: does all the calculations and comparison logic that the computer needs. The control unit organizes activities in the processor while the Input/Output unit deals with data coming and going in the processor. Before the bits are processed, the registers make a high speed storage area for the 1s and 0s

**Pipelines**
Pipelines are separate internal buses and processors have several that operate at the same time. Pipelining is basically changing how the CPU handles instructions.

_**Guiding Question**_
1.) The chapter portrays pipelines as a unquestioned benefit, but can you think of any downsides to pipelining, or any scenarios where pipelining may not be effective?

pipelining is not only extremely complicated to do but also can lead to a break down if pipelining can not be used with the set of instructions you are using. 


## Cache

Cache memory: fast memory designed to increase the speed of a processors operations. Whatever data that the CPU is looking for, cache provides a way to access that information quickly. If the information is not in cache then the CPU will look for it in the RAM, and if it is not in the RAM either then the CPU will get it from the hard drive and place it in the cache (or the main memory)

Different Levels of Cache:
* L1 Cache: integrated into the processor
* L2 Cache: in the processor packaging but not the CPU (on-die cache)
* L3 Cache: commonly found in powerful processors located in the CPU on-die or the motherboard.


![Cache analogy Diagram](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/03fig06.jpg)
    
 Figure 3.6 of [Complete CompTIA A+ Guide to IT Hardware and Software, Seventh Edition - Chapter 3](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/ch03.html#ch03lev1sec2)

     System performance mostly depends on how efficient the cache controller is but sometimes the more cache memory a system has the better it performs. 

_**Guiding Question**_
2.) Consider the tasks you typically use your personal computer for. Would you benefit more from increasing the amount of cache/RAM (faster access, but more expensive) or disk storage (slower, but cheaper)?

With the way that I use my personal computer I would benefit more from increasing the disk storage. As a college student money is tight and I don't use my personal computer to play games or run any heavy programs that I need to be able to move fast on.


## Clocking
Clock: an electronic component that provides timing signals to all motherboard components.
A PC's clock is normally measured in MHz.
A clock signal is used to control the 1s and 0s move in out and out of the processor. One cycle goes from one point one the sine wave to the next point that is in the same place. On old computers data is sent once during a clock cycle. Then it was upgraded to twice every cycle and now data is sent four times every clock cycle.


## Graphics Processing Unit (GPU)
GPU: a video adapter processor that assists in video communication between the video adapter and the system processor. Also known as video processor

If you want better video performance on your computer you would buy a video adapter that has a GPU. If you have an integrated GPU(iGPU) an outside video card is not required and data is processed faster with less use of power. GPUs contain many smaller core processors. Computer systems can have multiple GPUs. iGPUs can have their own cache memory or share it with the CPU. They can also be apart of the chipset or be included with CPU on-die.

## Processor Cooling
Processor cooling is important to the computer

methods of processor cooling:
* Heat Sink: a type of metal that is attached to the top of the processor or motherboard. Heat is moved from the processor to the heat sink and then blown back by the air
* Fan: fans can be attached/installed in cases
* Thermal Paste: A paste applied to the top of the processor to attach the heat sink. Disperses the heat evenly between the processor and the heat sink.
* Liquid Cooling: Circulated through the system. Processor heat is moved from the cooling. The hot liquid will be transported to the back of the system and released out the case.
* Passive Cooling: A heat sink that does not have a fan attached.

The processor will be the largest chip on the motherboard with no fan attached.



Reference: [Complete CompTIA A+ Guide to IT Hardware and Software, Seventh Edition - Chapter 3](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/ch03.html#ch03lev1sec2)