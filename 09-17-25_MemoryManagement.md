## Overview
The project reset without error or anything just reset can see on the serial monitor because it stack overflow
**To Fix the issue:**
3 Memory
- **Static Mem**: Build-Time, Global variable
- **Stack**: Automatic, Local variable
- **Heap**: Dynamic, On-demand memory.
The problem is the stack and heap is opposite each other if it collide then it crash
![](images/Pasted%20image%2020251009190200.png)
### RTOS Memory
RTOS have multiple task each task have a TCB (Task Control Block) both have a shared memory pool.
### Dynamic Alloc
We can't use c function. RTOS function already provide for it.
**Standard** malloc() is not thread-safe it may corrupt the entire task.
**RTOS** pvPortMalloc()
### Managing Task Stacks
When create a new task should specific the stack size bytes.
When the task is runout of the stack then it reset.

To monitor the stack size we can use a function called 
```c++
uxTaskGetStackHighWaterMark()
```
To determine the minimum amount of stack space. From the above we need to multiply it by 4 to get the remain space in bytes if close to 0 then it out of stack space.
### Custom Heap Manager
Memory  Capabilities
![](images/Pasted%20image%2020251009191409.png)
### How Memory Leaks Crash
![](images/Pasted%20image%2020251009191450.png)
### Overview Summary
- Use **pvPortMalloc()** to allocation and also used to free the space with **vPortFree()**
- Monitor stack using **uxTaskGetStackHighWaterMark()**
- In ESP32 have a custom heap so it didn't match the heap1-heap5
## Memory
The memory have 3 part **static**, **stack**, **heap** in the RTOS context.
Static: It won't grow it static
Heap and Stack gonna go toward each other then it memory leaks.
For heap need to malloc and free the space prevent the memory leaks. 
Using malloc/free()  is thread-safe to prevent the data collide together between the low priority that is going to allocate but not finish by the higher priority (queue, mutex, semaphore).
## Memory Concept
- Static
- Stack
- Heap
![](images/Pasted%20image%2020251009203300.png)
### Static
It allocate at the build time, like a global and static variables. It have a fixed size.
### Stack
It automatic allocate the local variable, function, return addresses.
Risk of it is stack overflow
### Heap Memory
Programmer need to explicit defined  (dynamic allocation). It may cause the memory leaks if using a malloc but don't free.

### RTOS Memory Allocation
![](images/Pasted%20image%2020251009210943.png)So if the programmer want to program it need to define the stack size it also create their own **task control block to each** so **after finish** the task then it need to **delete the task** to **free the stack**. But must not delete the static task.
So we need to config
```c++
#define configSUPPORT_STATIC_ALLOCATION 1
```
#### Task Control Block (TCB)
TCB store
- **Task state** ready, running, suspend, blocked
- **Stack pointer** it virtual to context switch use point to the task in task lists
- **Priority**
- **Task name**
#### Task Stack
- **Stack stores**: local variables, function calls, **CPU registers** during context switch when it going to do another task it will store in this section.
- **Function Calls**: When function calls it will return the address and push onto the stack.
- **Context Switching**: keep the CPU variable to store the current value here to allow when it comeback it the same value.

| ฟังก์ชัน          | การจัดสรรหน่วยความจำ  | ข้อดี                       | ข้อเสีย                             |
| ----------------- | --------------------- | --------------------------- | ----------------------------------- |
| xTaskCreate       | Dynamic (heap)        | ใช้งานง่าย, ยืดหยุ่น        | อาจเกิด fragmentation, ขึ้นกับ heap |
| xTaskCreateStatic | Static (user-defined) | เสถียร, ไม่มี fragmentation | ต้องจัดการ memory เอง, ไม่ยืดหยุ่น  |
### Memory Leaks
- Forgetting to free memory
- Heap and Stack growth then it collide together and bamm.

### Memory Management in RTOS
![](images/Pasted%20image%2020251009213209.png)
Use the **vPortMalloc()** not **malloc()**
For the FreeRTOS have 5 files it is a algorithm that take care of the memory it a memory that defragment or fragment.
Example it like a box for storing something if that thing fit the box then you stay at that level if don't fit just to a higher level to find a box that fitted that.
1. **heap_1:** very simplest, does allow to free the memory **(not good useless)**.
2. **heap_2:** allow free but not if there have a lots of box it just connect the box together but it use it own box hole not expanded. 
3. **heap_3:** use to wrap malloc() and free() for thread safety.
4. **heap_4:** can use many area of the pointer that may point to another box.
5. **heap_5:** same heap 4 but have ability to expand the heap across non-adjacent memory area (not connected box).
But in ESP32 have their own implement of memory management.
### Memory Management in ESP32
ESP32 is duo-core allow-many memory implementation like it can **attach another memory to make it bigger memory**. The heap implementation is different to the free RTOS standard.
![](images/Pasted%20image%2020251009191409.png)
Like the SPI RAM for external RAM.
In ESP32 can be use the function **pvPortMalloc()** and **vPortFree()** because it also FreeRTOS but in the ESP32 have an extender version that can use with the external memory with a specific section (จำนวนอะไรเท่าไหร่ ) **heap_caps_malloc()** and **heap_caps_free()**.
