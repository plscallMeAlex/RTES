## Review
The core problem:  Chaos in Concurrency
- the tasks need guard to protect the shared resources
### Toolkit
- **Queues:** data passing between a tasks and ISR
- **Mutexes:** For ensuring the mutual exclusion (only one task at a time)
- **Semaphores:** For signaling event or message it can be any number or resources (used to signal available).
## Overview
The semaphores we can think it as a traffic card for memory make sure all task can work together.
It use to prevent to collide of the resource make a race condition.
### Semaphore in RTOS
It act as the gatekeeper make sure all task work together. 
#### Binary Semaphore
We can think it as a chair that another person need to wait the person who sit the chair is standup.
![](images/Pasted%20image%2020251010143031.png)
It act like a single key or token and have a signaling it available or unavailable or not. It have ISR to given the semaphore and then taken the semaphore.
#### Counting Semaphore
IT have a resource counter to track it available. It managing the whole available. It used to see the availability of the slot for using the resource. For example restroom having a lot of rooms so if it have an empty room so you can enter but if it not have they need to wait. The counting semaphore is the watcher of it.
### Semaphore or Mutex
![](images/Pasted%20image%2020251010144306.png)
**binary semaphore** ตอนที่จะ synchronized ข้อมูลหรือส่งกันระหว่างงาน โดยไม่มีการถือสิทธิ์ (ownership) ของตัวล็อก
**mutex** จะใช้เมื่อต้องการควบคุมการเข้าถึงทรัพยากรแบบ mutually exclusive หรือการล็อกส่วนของโค้ดที่มีการใช้งานร่วมกัน
(owner คือ mutex จะล็อคจะเป็นคนถือกุญแจ และปลดได้คนเดียว semaphore ทุกคนสามารถปลดได้มีกุญแจ)
## Semaphore

### Binary Semaphore
- Gatekeeper or a counter
- States: Can only be **given (available)** or **taken (unavailable)**
- ISR task signaling or handling button presses.
It quite similar to the mutex but different it like single token or key. 

The mutex is represent the owner it don't have priority inheritance () but semaphore is like if something happened **signal it**.
Binary Semaphore don't represent priority inheritance it  upgrade the priority temp of the lower task to higher priority finish then reduce back.
#### Binary Semaphore Creation
- Creation: Using xSemaphoreCreateBinary()
- Waiting Task: Call xSemaphoreTake(semaphoreHandle, portMAX_DELAY)
- Signaling Task/ISR: Call xSemaphoreGive() or xSemaphoreGiveFromISR().
- Initial State: Taken state then it waiting task
#### Different Binary Semaphore, Mutex
- Usage: Bin Sem use to synchronized between a tasks or between a task and ISR while mutex used to guard the resource.
- Ownership: Bin Sem no owner so any task can take or give while mutex have an ownership that said if taskA lock the resource then taskA must be open the resource (only one) taskB can't open.
- Priority Inheritance: Priority Inversion might occur in Bin sem while the mutex can do priority inheritance.
- Initial State: BinSem taken (wait until event happened), mutex given (available)
- ISR Integrate: Suitable for semaphore because it may signaling the ISR using xSemaphoreGiveFromISR(). for the mutex not suit because priority inheritance only makes sense between tasks,  ISR cannot block to wait for the mutex.
### Counting Semaphore
It use to manage the pool of resources. To manage fix number of the resource that task want to use at the same time.
```c
#define MAX RESOURCE 3
SemaphoreHandle t xResourcePoolSemaphore;
xResourcePoolSemaphore = xSemaphoreCreateCounting(MAX_RESOURCES, MAX_RESOURCES);

// checking if the pool is available.
if (xSemaphoreTake(xResourcePoolSemaphore, portMAX DELAY) == pdTrue) {
	// do something
	
	xSemaphoreGive(xResourcePoolSemaphore); // Release
}
```
### Summary FreeRTOS
![](images/Pasted%20image%2020251015155655.png)
Priority Inheritance can occur in mutex. It temporary increase the priority then after finish. The semaphore is just signaling but the mutex is just protecting the data. 
Push button will be take the semaphore from the ISR.
If using a mutex to ISR the button available push or mutex the display if finished must give it back.
If just signaling it just wait until finished the loop. ISR don't want priority inheritance.
Mutex Represent priority inheritance and it take a longer time to check what happened but for semaphore is shorter than a mutex because signal it.

If don't care about running speed use mutex. Running speed semaphore is faster and don't represent the owner also smaller.
Use mutex if we care about priority inheritance. If don't care want a quick and short using semaphore (binary semaphore).

If some task very high priority use activate context switch to switch to that task now for the mutex.

### Task Synchronization
Using ISR for the button pressed

```c
const int  BUTTON_PIN = 27;
const int I2C_SDA = 21;
const int I2C_SCL = 22;

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define SCREEN_ADDRESS 0x3C 

SemaphoreHandle_t mutex_display_value;
SemaphoreHandle_t button_semaphore;
uint8_t display_value = 1;
```
