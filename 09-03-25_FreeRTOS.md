**FreeRTOS** is a real-time OS for micro controller and microprocessor that used a bit of power. FreeRTOS is the lightweight OS that helping on multitasking because having a faster kernel that robust and precise on the งานที่ละเอียดอ่อน มันพยายามลดความซับซ้อนเพื่อให้ใช้งานได้รวดเร็ว

## **Characteristic**
Deterministic performance that we can **strict priority that we control priority-based scheduling** Higher priority will run first.
**Multitask** but it concern about the resource (we solve by queue, mutex, semaphore)
Minimal latency
Scalability and resource optimization because small then it need to minimal as much as it can.

**Realtime necessary! time sensitive**
If don't care about time then use super loop.
**If care then do RTOS**

## **Polling vs Task**
It use to handle the input and events within super loop. The pooling can do on the small that not have time concern. But if the project is larger then their will have a lot of tasks then when we sent event they need to wait until the pointer go to that tasks.
![](images/Pasted%20image%2020251008024148.png)

 Normally we **split into a task (a function).**
 ![](images/Pasted%20image%2020251008024758.png)
It don't have to finish the task just do at this step then save to register stack the progress then go to the next task.

The Illusion of Concurrency
- RTOS ที่จริงใช้ตัว Time sharing เพื่อสร้างภาพลวงว่า program รันได้หลายอย่างพร้อมกัน
- It will save the current program's then reload the another program registers for เพื่อให้รัน program ได้ต่อเนื่อง
The above apply to the RTOS today 

### Preemptive & Non-preemptive
![](images/Pasted%20image%2020251009140307.png)
Preemptive : Task จะต่อไปที่จะรันจะตัวที่ priority มากที่สุด (function called new) 
Non-Preemptive : Task แต่ละตัว priority same 

#### Preemptive Scheduling
It the hardware timer interrupt to send time stop save every thing If no one want to run during this time it will idle if it found higher priority it will save current state then process the higher priority.

From this scheduling หรือการ execute ต่อๆ กันเป็น 1 task as one task it called **preempts another**

**One task can preempt another task to continue execution**

### Tasks:
งานซักงานที่ไม่เกี่ยวข้องกับงานอื่นเลยเปรียบเสมือนงานบ้านต่างๆ 
Washing, Cleaning, Gardening แต่จะมีลำดับความสำคัญแตกต่างกัน
### Schedulers:
ตัวที่เอาไว้เลือกว่าจะทำอะไรก่อนดีตามลำดับความสำคัญ. Preemptive scheduler คือเราสามารถส่ง interrupt a งานที่ความสำคัญน้อยไปที่งานที่มีความสำคัญมากกว่า 
Note:
Higher number = Higher Priority (1 = low, 5 = high)
0 = Idle, 1 = main task, 18 = TCP/IP, 24 Highest time critical ops.
### Time Slicing
Using a round-robin if the task was in the same priority share CPU time
### Idle Task
Run when no task have 0 priority. 
### Issue ?
If it have a task that independent another task the FreeRTOS provide a mechanism like
**queues**, **semaphores**, and **mutexes** to avoiding without crashing.
### ISR
It a function that will use when interrupt another.
**suffix:**
xSemaphoreGiveFromISR() **Don't use from the OS subject use only the FreeRTOS provided**
### Data Types
It have there own function so pls use that provided function for RTOS.
```c++
TickType_t: 32 bit uint set as 1 ticktime = 1ms
BaseType_t: 32 bit uint
```
### Variable Names:
Prefixes
- x Indicate a variable BaseType_t 16-32 bit
- u Indicate an uint
- p Indicate a pointer
- v Indicate a void function
- c Indicate a character type
### Example

```c++
xTaskCreate(taskfunction, taskname, stack_size, parameter, priority, taskhandlefunc)

xSemaphoreGiveFromISR() // give back
xSemaphoreTakeFromISR() // Lock
```
Macro
```c++
/// Inside the FreeRTOSConfig.h
configUSE_PREEMPTION, configTICK_RATE_HZ

pd // portable data boolean 
pdTRUE, pdFALSE

port 
```