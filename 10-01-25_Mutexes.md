## Overview
In the multitasking if access the shared resource it may cause to a chaos so the mutex will a resolver for that chaos.
### Mutex (Mutual Exclusion)
The resource guardian. It locking mechanism that make sure that only 1 task can access the global resource.
![](images/Pasted%20image%2020251010031513.png)
### The Dual-Core Twist
In ESP32 have dual core so it can doing 2 task in parallel and can access to the shared resource from their core. Design for Symmetric Multiprocessing (SMP) core shared the same memory and run by the one OS.
#### Single Core
One CPU core runs one task if don't want to access the resource then just disabling interrupts protects.
#### SMP
Two CPU cores run task simultaneously. When disabling the interrupt on one core does not protect resources.
### Lock
**Problem**
**Priority Inversion** like it have some small priority task is locking the resource but i have a high priority that need to use that resource this may cause to halt
**Solver**
**Priority Inheritance** it will boost up the lower priority task to match the higher priority task that waiting it use to minimize the waiting of the critical task.
### Mutex & BinSemaphore
Mutex include the priority inheritance
Binary Semaphore does not include the priority inheritance.
### Code
xSemaphoreCreateMutex() it return a reference refer to lock
xSemaphoreTake() take the lock with
portMAX_DELAY tells task to wait as long as needed
xSemaphoreGive() to release the lock 

## Mutex
**What is a Mutex?**
• Mutex stands for **MUT**ual **EX**clusion. It is a special kind of binary semaphore used specifically for resource management between tasks.

Its core purpose is to guarantee that **only a single task has access to a shared resource** at any given time.

A mutex acts as a **locking mechanism or a "token"**.

The mutex protects the **"critical section"** of code—the specific part that accesses the shared resource—thereby making that section thread-safe.

How Mutexes Work: The Token Analogy
1. A single token is associated with the shared resource (e.g., an LCD or a global variable).
2. To use the resource, a task must first **"take"** the token, becoming the token holder.
3. While a task holds the token, no other task can access the resource. If another task attempts to take the token, it will be blocked and forced to wait until the token is available.
4. When the task is finished with the resource, it must **"give back"** the token.

This process serializes access to the resource, successfully preventing race conditions and data corruption.

IV. Implementing Mutexes in FreeRTOS
FreeRTOS provides a simple API for creating and using mutexes, requiring the inclusion of `<semaphore.h>`.

1. Create the Mutex

A global handle is necessary to reference the mutex: `$SemaphoreHandle\_t xMutex;$`

The mutex must be created in the setup function before tasks that use it are created: `$xMutex = xSemaphoreCreateMutex();$`

2. Take the Mutex (Lock)

Before entering the critical section, a task must attempt to take the mutex: `$xSemaphoreTake(xMutex, portMAX\_DELAY);$` Using `$portMAX\_DELAY$` indicates that the task will wait indefinitely if the mutex is not currently available.

3. Give the Mutex (Unlock)

After the critical section is complete, the task **MUST** release the mutex: `$xSemaphoreGive(xMutex);$`

By implementing this locking mechanism, the read-modify-write operation on the shared variable becomes **atomic** from the perspective of other tasks, ensuring the output is a clean, sequential count, thus fixing the earlier race condition problem.

V. Deadly Pitfalls and Advanced Features

A. Priority Inversion and Priority Inheritance

**Problem: Priority Inversion** Priority inversion is a problem that occurs under the following scenario:
![](images/Pasted%20image%2020251017221919.png)
1. A low-priority task takes a mutex.
2. A high-priority task needs the same mutex and is forced to wait (blocked).

3. A medium-priority task (which does not need the mutex) becomes ready and preempts the low-priority task.

**Result:** The high-priority task is now effectively blocked by the medium-priority task, which can potentially break real-time guarantees of the system.

**FreeRTOS Solution: Priority Inheritance** Priority inheritance is a key feature that differentiates mutexes from standard binary semaphores. If a high-priority task blocks while waiting for a mutex held by a low-priority task, the scheduler temporarily raises the priority of the low-priority task to match that of the waiting high-priority task. This action ensures that the low-priority task can finish its critical section and release the mutex as quickly as possible, minimizing the duration that the high-priority task is blocked.

B. Deadlock

**Deadlock** is a critical design flaw where two or more tasks are blocked forever, each waiting for a resource that the other is holding.

**Classic Deadlock Scenario:**

• Task A takes Mutex 1.

• Task B takes Mutex 2.

• Task A now tries to take Mutex 2 (and blocks, waiting for Task B).

• Task B now tries to take Mutex 1 (and blocks, waiting for Task A). Both tasks are stuck indefinitely.

C. Recursive Mutexes (Self-Deadlock Solution)

A single task can cause a **Self-Deadlock** if it attempts to take a mutex it already holds. FreeRTOS offers **Recursive Mutexes** to solve this. A recursive mutex can be "taken" multiple times by the same task. However, the mutex is only actually released after it has been "given" back the same number of times it was taken.