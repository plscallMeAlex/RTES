## Overview
It was a software bug that freeze the tasks. It concurrency problem like different task try to use the same thing at the same time.
### Dining Philosophers problem
Five philosophers sit at a table to eat noodle, each needs two chopsticks. But there is only one chopstick between each philosopher.
- Philosophers: Tasks / Threads
- Chopsticks: Mutexes / Semaphores
- Bowl of Food: Shared Resource
#### Starvation
It the tasks that never have a chance to run like philosopher have a chance to eats. Imagine like two high-priority tasks or philosophers pick the chopstick fast so other stuck don't have a chance to eat. High priority task is stay using the resource so the low-priority didn't run at all.
**Key:**
- High-Priority Task: Run infinite loop never yields or blocks
- Low-Priority Task: Remain in ready state but never get to the running state.
**Solving:**
- Make high-priority tasks block or yield using vTaskDelay()
- Implement Aging to temporary boost the priority of the lower-priority to get a chance to running.
#### Deadlock
The all philosophers pick up their left chopstick at the same time? So no body can eat because everybody is waiting for the right chopstick.
##### Deadlock Cycle
![](images/Pasted%20image%2020251017010114.png)
##### Solution Hierarchy
![](images/Pasted%20image%2020251017010227.png)
#### Priority Inversion
High-priority task is waiting for low-priority task.
![](images/Pasted%20image%2020251017010435.png)
##### Solution for priority inversion
Priority Inheritance is the solution for solving the priority inversion. By increase or boosting the number of low priority temporary to finish the job then the priority go down.
![](images/Pasted%20image%2020251017011414.png)
## Task Starvation, Deadlock and Priority Inversion
### Task Starvation
If have task with different priority. High priority task keep running and prevent the low-priority task to run (not have a chance to run) because the context switch will do a high priority task first.
### Strategies to solve the Task
- **Correct Priority Assignment** or if it have multicore run the high priority task in another and the lower priority task in the other core.
-  **Time Slicing for Equal Priority Tasks** (Default): If the same priority will run equally
- **Priority Inheritance** (for Mutexes) 
- **Never use delay** because it will halt the CPU do nothing or yield we use the taskYIELD() or vTaskDelay() instead. So if use this it will make the other task to run.
- **Use Event or Interrupt** to notify the high priority task 
- **Priority Aging**: Use vTaskPrioritySet() to increase the low priority task until it have the same priority then reset the aging to 0. Aging is the global variable. We can set the mechanism that can count or monitoring task. 
### Deadlock
Deadlock it occur when tasks are stuck on waiting for resource that hold by others.
#### Deadlock Happens?
1. Mutual Exclusion
2. Hold and Wait
3. No preemption
4. Circular Wait
![](images/Pasted%20image%2020251017020032.png)
#### To Prevent
1. Break the circular wait by resource hierarchy like if take A take B then need to return B and A. 
2. Breaking Hold and Wait should bounded a wait times instead of using the portMAX_DELAY use a short timeout xSemaphoreTake(MutextB, pdMS_TO_TICKS(100))
3. Resource Manager Task (Task manager) to manage which task should be activate which task is should a resource.
### Priority Inversion
Happened when high priority task, medium priority task and low priority task. Low priority task hold mutex but high priority task want that mutex but medium starvation the low priority task to run then it occur the priority inversion. **High priority task force the low priority task to release the mutex or shared resources**.
#### Occur ?
- Missed Deadlines
- Unpredictable Latency
- System Malfunction/Reset like it have to reboot itself forever because some of delay might didn't feed the watchdog to it will restart.
#### Solution to prevent it
- Priority Inheritance Protocol (default) When a **low-priority task** holds a resource needed by a **higher-priority task**, temporarily **inherit the higher priority** until it releases the resource.
- Priority Ceiling Protocol more complex and overhead. When a **low-priority task** holds a resource needed by a **higher-priority task**, temporarily **inherit the higher priority** until it releases the resource.