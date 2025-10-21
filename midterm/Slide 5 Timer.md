# Clock
Clock Source = "หัวใจ" ของ MCU → กำหนดจังหวะการทำงานทั้งหมด
- เลือก clock แบบไหนขึ้นกับ **งานที่ต้องการ (แม่นยำ vs ประหยัดไฟ)**
- RP2040 ใช้ **12 MHz crystal** + **PLL** เพื่อสร้างความถี่สูง และสามารถปรับลดได้ตามต้องการ
# Timer
Timer is peripheral that use clock to track time. 
Timer used to sending an **periodic event**, **precise measurements**, **generate signal (PWM)**.
Timer contain is base on the MCU Arm Cortex M use SysTick Timer.
## What timer can do ?
- Interrupt generator (like counter reach to zero OVF).
- Basic Operation like increment and decrement counter, during counting use the internal clock system or an external clock system.
## Basic Act Timer.
Separate to 3 Main mode.
- Counter Mode
- Capture Mode
- Compare Mode.
### Counter Mode (โหมดนับปกติ) .
Do the normal operation of a **Timer**. Up in basic MCUs. 
- Primary func is to **generate (IRQ)** when the counter is **reaches (FFFF) and overflow** (OVF) 
- to measure the **delta time of event (external events)**.
- use in delay จับเวลาหรือ tick.
### Capture Mode (โหมดจับค่าเวลาหรือวัดเวลาของเหตุการณ์).
Used to measure the **timer width of external events**. When found the edge signal at Capture leg  ฮาร์ดแวร์จะ **คัดลอกค่า CNT ไปเก็บใน Capture Register (CCR)**.
- **signal on GPIO pin** by using a hardware.
- found edge on the GPIO will capture that .
#### **Won't use the interrupt in the Counter Mode**
because found latency + Jitter (ถ้า interrupt priority สูงกว่ามาจะทำให้ต้องต่อ queue interrupt เพื่อที่จะไปเอาค่ามาทำให้การ อ่านค่า timer ไม่ตรงกับค่าจริง).
**ที่ไม่นำมาใช้ก็เพราะการที่ interrupt จะ execute จะมีในการ execute ของมันและเรื่อง priority ของ interrupt ที่จะต่อคิวกัน**
##### Solution of capture mode.
Hardware (latch) จะจับค่า counter ไว้เมื่อเจอ edge ของ สัญญาณ.
### Compare  (โหมดเปรียบเทียบ).
Set the threshold value when the counter reach that value  MCU command the GPIO to update status from (High to Low) 
- PWM generator.
Time Interval = (Load value + 1) x CLK Period (Timer จะวนรอบทุกๆ กี่วิ)
CLK Period  = 1 / Clock Frquency.
# SysTick
It a timer that have inside the CPU arm cortex M don't need MCU peripheral and in **countdown timer format of 24 bit**.
- Create periodic interrupt for RTOS like preemptive (can't interrupt anytime ) task scheduling.
- Can use as a timer or creating a delay.
## How it Work ?
Loop this step iteratively:
- Load the Reload Value to the **SYST_RVR**
- SysTick countdown from Reload Value -> 0
- Then ยิง interrupt (SysTick IRQ) 
## Register
- **SYST_CSR** -> Enable the systick Timer bit 0, bit1 set the interrupt when reaches, bit 2 for clock source.
- **SYST_RVR** -> Value countdown (maximum 24 bit).
- **SYST_CVR** -> Current Value Register (if write 0 to it. It'll reset the time).
- **SYST_CALIB** -> MCU จะให้ค่ามาตรฐานสำหรับ 10ms tick (TENMS) เอาไว้ใช้อ้างอิง
## Setup Programming
1. ตั้งค่า **ENABLE = 1** → ให้ SysTick เริ่มทำงาน
    
2. ถ้าต้องการให้เกิด Interrupt ทุกครั้งที่นับถึง 0 → เปิด **TICKINT = 1**
    
3. เลือกแหล่งนาฬิกา → ส่วนใหญ่จะใช้ CPU Clock (**CLKSOURCE = 1**)
    
4. ใช้ **COUNTFLAG** เพื่อตรวจสอบว่า Timer หมดรอบแล้วหรือยัง (กรณีไม่ได้ใช้ interrupt)
```c
// 1 tick = 1/16MHz = 62.5 ns
// ต้องการ 1 ms = 16000 ticks
SYST_RVR = 16000 - 1;   // reload value
SYST_CVR = 0;           // เคลียร์ค่า counter ปัจจุบัน

SYST_CSR = (1 << 0)     // ENABLE = 1
         | (1 << 1)     // TICKINT = 1 (เปิด interrupt)
         | (1 << 2);    // CLKSOURCE = 1 (ใช้ CPU clock)
```
# Watchdog Timer
Countdown time in MCU when reach 0 reset auto
## หลักการทำงาน
- โปรแกรมจะต้องคอย **“ให้อาหาร / Kick / Feed” Watchdog** เป็นระยะๆ (คือเขียนค่ารีโหลดใหม่ให้มัน)
- ถ้าโปรแกรมทำงานปกติ → มันจะเตะ WDT ทันเวลา → WDT ไม่หมดอายุ
- ถ้าโปรแกรมค้าง → ไม่มีการเตะ WDT → ตัวนับถึง 0 → MCU รีเซ็ตตัวเอง
## เมื่อ WDT หมดเวลา (Expiration)
- ส่วนใหญ่ → **รีบูต MCU** (reset ทั้งระบบ)
- บาง MCU → อาจตั้งได้ให้ทำอย่างอื่น เช่น interrupt ก่อน reset
## การยกเลิก (Cancellation) หรือการจัดการ
- ปกติ WDT **มักปิดไม่ได้ง่ายๆ** (เพราะเป็น safety feature)
- บาง MCU ต้องมีการเขียนค่าเฉพาะ (unlock key) ถึงจะหยุดได้
- การใช้งานจริง:
    - ต้องเขียนโค้ดเตะ WDT เป็นช่วงๆ
    - อย่าเตะบ่อยเกินไปจนไม่ได้เช็คว่าระบบค้างจริงหรือไม่
    - ใช้คู่กับ **error handling** เพื่อให้รีเซ็ตระบบแล้วกลับมาทำงานใหม่ได้
# Real Time Clock (RTC)
RTC = **นาฬิกาจริงใน MCU** ที่เก็บเวลาในรูปแบบวัน/เดือน/ปี ชั่วโมง/นาที/วินาที
- ใช้สำหรับระบบที่ต้องการ **เวลาแบบมนุษย์เข้าใจได้**
- ทำงานต่อเนื่องแม้ไฟดับ (ใช้แบตเล็กๆ)
- ใน **RP2040** ก็มี RTC ในตัว