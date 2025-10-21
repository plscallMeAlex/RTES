Communicate กันยังไงระหว่าง task in RTOS. Multitasking สื่อสารกันยังไง เช่น ผ่านพวก queue, mutex, semaphore, shared_memory.
## Why ITC
- ถ้าเรามีหลาย task ที่ทำต้องการที่จะ shared ข้อมูลเช่นอ่านค่าจาก sensor แต่อีก task นึงต้องการที่ข้อมูลจากที่อ่าน sensor. อีก task ทำหน้าที่ส่งข้อมูล ไป show in dashboard ซึ่งจากที่บอก มันมี dependency ของข้อมูลระหว่าง task เกิดขึ้น
- ITC จะช่วยให้ข้อมูล sync กันและทำงานได้ลื่นไหลและถูกต้อง
	- Queue ส่งข้อมูลแบบ FIFO เช่น sensor จาก data Task producer ไป consumer.
	- Semaphore/Mutex จัดการการใช้ข้อมูลร่วมกันให้ถูกต้อง
	- Direct talk notification (Event Group) แจ้ง Task ให้เริ่มงาน
## Queue
It a fundamental of ITC mechanism in FreeRTOS. FIFO data structure that task use to send and receive a data and it shared the queue for communication.
**Example:**
Task A อ่านข้อมูลจาก sensor และนำค่าเข้า queue
Task B รับค่าจาก queue มาแสดงผล
จะทำให้ Task A ส่งข้อมูลมาเรื่อยโดยไม่สนว่า Task B จะ render ข้อมูลเร็วแค่ไหน หรือเสร็จ task ตอนไหน
เพราะ Queue เก็บ Buffer ข้อมูลไว้ให้ Task B รอรับ
![](images/Pasted%20image%2020251009231835.png)
### ข้อดีของการใช้ queue
- ทำให้ข้อมูลไม่หายแม้สอง Task ทำงานไม่พร้อมกัน
- ป้องกันการแก้ไขข้อมูลซ้อนกัน
- decouple การทำงานระหว่าง producer/consumer
## Semaphores
Signaling and synchronization that can increase and decrease
- Binary Semaphores: it similar to mutex: It provide a key to the rest room it will give to one task and other task won't get it. **It allow only one task to have a key**.
- Counting Semaphores: it have many resource that can shared to many task.
- Best for signaling event and managing access to the resources.
It the access control pool of the resources using counter and synchronization.
## Mutexes
It a binary semaphores and it a short term of Mutual exclusion.
## Event Binary Groups
It need to wait one or more events to occur it allow a task to wait the events occur. It represent the 24-bit integer to identify the event (first 8 bit reserve by esp32.
It used for when the task is require multiple condition before execute and can doing a bitwise operation: The xEventGroupWaitBits() allow waiting for any (OR) or all (AND) of a specific set of bits to be set.
## Problem With Global Variables
The global variable may have this
- Data Corrupt
- Race Condition
So we use the queue.
### Data Loss
Multiple Task access and modify the variable may be un predictable data.
ใช้ data หรือแก้ data พร้อมกัน
### Data Corrupt Non-Atomic Access
If the task using like 4 tick (4 clock cycle to done) when use the global variable it may get a wrong data so it called non-atomic 
### Data Corrupt from Interleaved Writing
If the multiple tasks try to write the same data like a global struct cause the data corrupt
### Inefficient CPU Usage from Polling
Wasting CPU usage like pulling the data from the global variable instead of sleep state.
### Increased Complexity
Can manage but quite complex because it need to synchronize 
### Queues
FIFO concept 
![](images/Pasted%20image%2020251010015614.png)
### Queue Handle
Identifier for queue and declare queue as global. 
**Data Type:** can hold any data type make it flexible
#### Sending Data to a queue:
- xQueueSend(Handle, &DataPointer, BlockingTime)
- BlockingTime = is waiting time 
#### Receive Data from a Queue
- xQueueReceive(Handle, &BufferAddress (address of local variable), BlockingTime)
- BlockingTime: Ticks to wait if queue is empty
It will remove from the queue, other shift forward.

### Structured Queues: Sending a complex data
Define a typedef struct for combined data types.
- Create queue with appropriate sizeof() (sizeof(mystruct))
- Data Copying: Can be full struct by value or can be a pointer using vPortMalloc and vPortFree
### Queue Status Function
- uxQueueMessageWaiting(Handle): Number of items in the queue.
- uxQueueSpaceAvailable(Handle): Number of empty spaces
### ISR-Safe Queue Function
When using the ISR don't use the normal version of queue
**xQueueSendFromISR()**
and need to set the priority
None blocking ISR
### Queue Summary
- Queue enable safe, synchronized inter-task communication.
- Function: xQueueCreate(), xQueueSend(), xQueueReceive()
- Handle a lot of data type can be custom struct
- Using special queue for the ISR and task priorities.