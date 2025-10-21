## **Overview**
### 1. **SPI (Serial Peripheral Interface)**
- **การทำงาน:** SPI เป็นโปรโตคอลแบบ synchronous (มีสัญญาณนาฬิกา) ใช้สาย 4 เส้นหลัก: MOSI, MISO, SCK, และ SS (Slave Select) โดย Master จะควบคุมการส่งข้อมูลไปยัง Slave ทีละตัวผ่านสาย SS
- **จุดเด่น:** ส่งข้อมูลได้เร็วมาก (สูงสุดหลายสิบ Mbps) เหมาะกับงานที่ต้องการความเร็ว เช่น การอ่านข้อมูลจาก SD card หรือจอแสดงผลความเร็วสูง
- **ตัวอย่างในชีวิตจริง:**
    - **SD Card ในกล้องถ่ายรูป:** เวลาคุณถ่ายรูปแล้วบันทึกลง SD card กล้องจะใช้ SPI ในการส่งข้อมูลภาพจากหน่วยความจำไปยัง SD card อย่างรวดเร็ว
    - **จอ OLED/จอ LCD:** จอแสดงผลขนาดเล็กที่ต่อกับไมโครคอนโทรลเลอร์มักใช้ SPI เพื่ออัปเดตภาพได้ไว
### 2. **UART (Universal Asynchronous Receiver/Transmitter)**
- **การทำงาน:** UART เป็นโปรโตคอลแบบ asynchronous (ไม่มีสัญญาณนาฬิกา) ใช้สายแค่ 2 เส้น (TX, RX) สำหรับส่งและรับข้อมูลทีละ byte โดยทั้งสองฝั่งต้องตั้งความเร็ว (baud rate) ให้ตรงกัน
- **จุดเด่น:** ง่ายมาก เหมาะกับการสื่อสารแบบจุดต่อจุด (point-to-point) เช่นระหว่างไมโครคอนโทรลเลอร์กับคอมพิวเตอร์ หรือโมดูลสื่อสาร
- **ตัวอย่างในชีวิตจริง:**
    - **Serial Console:** เวลาคุณเสียบสาย USB-to-Serial เพื่อ debug โค้ดบนบอร์ด Arduino หรือ ESP32 จะใช้ UART
    - **โมดูล GPS หรือ Bluetooth:** โมดูลเหล่านี้มักสื่อสารกับไมโครคอนโทรลเลอร์ผ่าน UART
### 3. **I2C (Inter-Integrated Circuit)**
- **การทำงาน:** I2C เป็นโปรโตคอล synchronous ใช้สายแค่ 2 เส้น (SDA, SCL) สามารถต่ออุปกรณ์ได้หลายตัวบนบัสเดียวกัน โดยแต่ละตัวมี address ของตัวเอง
- **จุดเด่น:** ประหยัดสาย เหมาะกับการเชื่อมต่อเซนเซอร์หรืออุปกรณ์หลายตัวที่ไม่ต้องการความเร็วสูงมาก (สูงสุด ~3.4 Mbps)
- **ตัวอย่างในชีวิตจริง:**
    - **เซนเซอร์วัดอุณหภูมิ/ความชื้น:** บนบอร์ด IoT ที่มีเซนเซอร์หลายตัว เช่น DHT12, BMP280 มักใช้ I2C
    - **Real-Time Clock (RTC):** โมดูลนาฬิกาเช่น DS3231 ใช้ I2C ในการสื่อสารกับไมโครคอนโทรลเลอร์

---

### **สรุปเปรียบเทียบ**

| โปรโตคอล | จำนวนสาย | ความเร็ว                  | เหมาะกับงาน                  | ตัวอย่าง                  |
| -------- | -------- | ------------------------- | ---------------------------- | ------------------------- |
| SPI      | 4+       | สูง (10-50 Mbps)          | ส่งข้อมูลเร็ว, อุปกรณ์ไม่มาก | SD card, จอ LCD           |
| UART     | 2        | ต่ำ-กลาง (สูงสุด ~1 Mbps) | สื่อสารจุดต่อจุด             | Serial console, โมดูล GPS |
| I2C      | 2        | กลาง (สูงสุด 3.4 Mbps)    | อุปกรณ์หลายตัว, ประหยัดสาย   | เซนเซอร์, RTC             |

---
## Universal Asynchronous Serial Transmitter (UART)
It **asynchronous serial protocol**. Most found for the communication that **device to device** (M2M or P2P) communication protocol **simple to implement and use**.

**Wiring:** Having Transmitter (Tx) and Receiver (Rx) pin
**Clock** is using the internal clocks and the  agreed baud rate for send timing.
**Baud Rate:** Both must use the same baud rate to transmit and receive the data is the key to synchronize the data.
### Data Transmission (Packet Structure)
![](images/Pasted%20image%2020251017141458.png)
- **Start Bit**: Sending the logic low to start packet.
- **Data Bit (Data Frame)**: Is the content that send and the **data will be sent as the LSB (Least Significant Bit)**.
- **Parity Bit**: Used for error detection during data transmission. Help to debug it have a noise or mismatch baud rate.
	ODD Parity: Total of number 1 bits in the data frame plus parity must be ODD
	Even Parity: Total of number 1 bits in the data frame plus parity must be Even
	But it **can't use for detect the error that more than 1 bits**.
- **Stop Bit**: The transmitter send logic high 1-2 bits at the end of the packet.
### Hardware Flow Control 
This mechanism synchronizes the transmitter and receiver. It requires two extra wires: RTS (Request to Send) and CTS (Clear to Send). Each device uses RTS to signal readiness to accept data and reads CTS to see if it is allowed to send data.
### Error Correction
Using CRC for data correction.
### Interaction
The Microprocessor (MCU) accesses (reads or writes) the Rx/Tx data via a FIFO (First-In, First-Out) buffer register. An Interrupt Request (IRQ) is generated when a message is received or sent.

---
## SPI (Serial Peripheral Interface)
SPI is **synchronous protocol** it used to be an **interface between MCU and peripheral chips**.
It using a **master and slave model** while MCU act as a master and Sensor or Display act as slave. Operate as a full duplex mode.

Four Wiring Interface:
- **MOSI** (Master Out Slave In) or SDO
- **MISO** (Master In Slave Out) or SDI
- **SCK** (Serial Clock)
- **CS** (Chip select) or **SS** (Slave Select)

It **offer a high speed** ranging from 100 kbps to 10 Mbps but it **use for small distances**.
### Connection

1. Single Slave: Master control only 1 slave 
```
Master ---- MOSI ---> Slave
Master <--- MISO ---- Slave
Master ---- SCLK ----> Slave
Master ---- SS ------> Slave
```
2. Multiple Slave: Master control multiple slave
```
Master ---- MOSI ----> (Shared)
Master <--- MISO ---- (Shared)
Master ---- SCLK ----> (Shared)
Master ---- SS1 ----> Slave1
Master ---- SS2 ----> Slave2
```
### Data Transmission
SPI sending as a full duplex 
1. Master สร้างสัญญาณ **Clock (SCLK)**
2. Master เลือกอุปกรณ์โดยดึง **SS (CS)** ของ Slave ที่ต้องการเป็น LOW
3. Master ส่งข้อมูลออกทาง **MOSI** ทีละบิต
4. Slave อ่านข้อมูลเข้าพร้อมส่งข้อมูลกลับทาง **MISO** ทีละบิต
5. เมื่อครบ 8 บิต (หรือมากกว่า ขึ้นกับอุปกรณ์) → จบการส่งข้อมูล
6. Master ปล่อย SS เป็น HIGH เพื่อยกเลิกการเชื่อมต่อกับ Slave
### Clock Setting
It define 2 parameters represent the relationships between clock signal
1. **Clock Polarity (CPOL)**: Indicates the idle state of the clock signal
	- CPOL = 0: Clock is low when idle.
	- CPOL = 1: Clock is high when idle.
2. **Clock Phase (CPHA)**: Determines which clock edge data will use.
	- CPHA = 0 Sample data on leading edge (Rising Edge)
	- CPHA = 1 Sample data on trailing edge (Falling Edge)
So it will have 4 combination of it:
• Mode 0: CPOL = 0, CPHA = 0
• Mode 1: CPOL = 0, CPHA = 1
• Mode 2: CPOL = 1, CPHA = 0
• Mode 3: CPOL = 1, CPHA = 1

สมมุติว่า Master จะส่งข้อมูล `10110010` ไปยัง Slave
- MOSI จะส่งข้อมูลทีละบิตตามจังหวะ SCLK
- MISO จะส่งข้อมูลกลับมาพร้อมกัน (Full Duplex)
- ทุกครั้งที่สัญญาณ Clock สลับขอบขึ้น-ลง จะอ่าน/เขียน 1 บิต
### Pros
- Don't need address of the slave
- Fast Point to point connections
- allow streaming/constant data
- simple, convenient, low cost
### Cons
- Need a lot of wire
- Not suitable for complex or high-reliability systems
- No acknowledgement from the receiver
- No error checking.
---
## I2C (Inter-Integrated Circuit Bus)
Is a **synchronous Serial protocol** for short-distance interconnection within a single piece of equipment like MCU to sensor.
### I2C Process
I2C use only 2 wire
- SDA (Serial Data) for sending a data
- SCL (Serial Clock) for signal the control clock speed
On the SDA wire is the bidirectional operate in half duplex.
**Hardware:** It uses an open collector (or open drain) design. A single pull-up resistor (2.2k - 4.7k) is connected to each line. So we need to check which pin in MCU provide for it.
### Model
Master and Slave can be multi master model
### Addressing
The first data that master send is "Address Byte"
Contain:
- 7 Bit: Address if the device
- 1 Last Bit (LSB): for tell the direction
	- 0 = Write
	- 1 = Read
### Communication
Having the start & stop condition

| Condition           | Explanation                                   |
| ------------------- | --------------------------------------------- |
| Start Condition (S) | SDA change from HIGH to LOW while SCL is HIGH |
| Stop Condition (P)  | SDA change from LOW to HIGH while SCL is HIGH |
### Write Operation
- Master ส่ง **Start Condition (S)**
- Master ส่ง **Address Byte** (7-bit Address + W=0)
- Slave ส่ง **ACK** (ดึง SDA ลง LOW 1 บิต)
- Master ส่ง **Register Address** (เช่น ตำแหน่งในเซนเซอร์)
- Master ส่ง **Data Byte(s)** (ข้อมูลที่จะเขียน)
- Master ส่ง **Stop Condition (P)** เพื่อจบการสื่อสาร
### Read Operation
- Master ส่ง **Start Condition (S)**
- ส่ง **Address + W (0)** เพื่อบอกว่าจะเขียนตำแหน่ง Register
- ส่ง **Register Address** (ที่ต้องการอ่าน)
- ส่ง **Repeated Start (Sr)** (ไม่ต้อง Stop ก่อน)
- ส่ง **Address + R (1)** เพื่อบอกว่าจะอ่านข้อมูล
- Slave ส่ง **Data Byte**
- Master ส่ง **NACK** (บอกว่าอ่านจบแล้ว)
- ส่ง **Stop Condition (P)**
### ACK / NACK
Every sent data of 1 Byte the receiver will send ACK 1 bit
- ACK (0) Success receive
- NACK (1) Not success or not response
### Pro
- Use only 2 wires for connection multiple of sensor or device
- Having address for easily separate the device
- ACK for verify the connection
- Use less pin and easy connect.
### Cons
- Speed is less than the SPI
- Half Duplex send and receive not the same time
- Must use a pull up resistor
- More complex than SPI
