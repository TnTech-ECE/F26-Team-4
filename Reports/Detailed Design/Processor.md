# **Detailed Design of Processor Subsystem-Hardware**

## **Function of Subsystem**
The function of this subsystem is to configure other subsystems such as the GNSS Module and Holdover Subsystem. It will also be responsible for hosting the software that runs the cybersecurity and disciplines the Holdover subsystem. Lastly, it will send the timestamps to clients.

## **Specifications and Constraints**

- **Shall be in the Raspberry Ecosystem and have the Standard 40 Pin Layout for ease of Integration with the NEO-M8T and other external modules**
- **Shall be able to run the PiOS Lite**
- **Shall have the ability to process and send UART,Serial,and PPS**
- **Socioeconomic Constraint: Shall be relatively inexpensive so that the system is available to as many individuals and organizations as possible as per our stakeholder**
- **Shall support the required processing and communication workload**

## **Overview of Proposed Solution**

To meet the proposed criteria: running PiOS Lite, standard pin layout, have the requisite peripherals, be relatively inexpensive, the solution chosen is the Raspberry Pi 3 Model B, paired with an 32 GB SD card[1].

<img width="300" height="300" alt="raspberry-pi-github" src="https://github.com/user-attachments/assets/e46ac416-a83d-44e8-90f1-98510df198a9" />
<img width="300" height="300" alt="sd-card-github" src="https://github.com/user-attachments/assets/2c6cd559-70a9-4681-9f6f-25f909f49a3f" />

We chose the Raspberry Pi 3 Model B due to several factors. Firstly, it has the capabilities to receive UART through two dedicated pins, GPIO 14, and GPIO 15. Secondly, it natively supports PiOS Lite, which is meant to run in the Raspberry Pi ecosystem. PiOS Lite lets the system run our main Network Time Server software, Chrony. Lastly, it has pins that allow reception of Pulse Per Second (PPS), which is important for accurate timing[2].

The 32 GB SD card is more than enough to run the chosen OS, while providing extra storage if it is needed.

### Raspberry Pi 3 Model B Specifications

| Specification | Description |
|---|---|
| System-on-Chip (SoC) | Broadcom BCM2837 |
| CPU | Quad-core 64-bit ARM Cortex-A53 |
| CPU Clock Speed | 1.2 GHz |
| GPU | Broadcom VideoCore IV |
| RAM | 1 GB LPDDR2 |
| GPIO | 40-pin extended GPIO header |
| GPIO Logic Voltage | 3.3 V |
| UART | Hardware UART (TX/RX) |
| Ethernet | 10/100 Mbps |
| Wireless Connectivity | 2.4 GHz IEEE 802.11 b/g/n Wi-Fi |
| Bluetooth | Bluetooth 4.1 and Bluetooth Low Energy |
| USB | 4 × USB 2.0 ports |
| Storage | MicroSD card |
| Video Output | Full-size HDMI |
| Camera Interface | CSI |
| Display Interface | DSI |
| Power Input | 5 V via Micro USB |
| Recommended Power Supply | 5.1 V, 2.5 A |
| Dimensions | Approximately 85 × 56 mm |
| Operating System | Raspberry Pi OS, including Lite |


### **Raspberry Pi Model B: Power Requirements[3]**

- **Needs a 5.1 V Supply**
- **Needs a 2.5 A Supply**
- **Uses a Micro USB Connection**
- **If Micro USB is unsuitable, use the 5 V input GPIO Pins**

These requirements will be discussed in the Power Supply Subsystem.

### **Raspberry Pi Model B: Thermal Requirements[4]**

- **Maximum Temperature for Operation is 85 Degrees Celsius**
- **Throttling of CPU and GPU start between 80 and 85 Degrees Celsius**
- **Default Soft Temperature is 60 Degrees Celsius**

To meet these requirements, the Enclosure Subsystem will have cooling mechanisms, and will be discussed more in-depth there.

## **Interfaces**

### **GNSS Interface**
On its own, the processor cannot receive or generate the Universal Timestamps that our system requires, and therefore, our system uses the NEO-M8T Hat, which retrieves and demodulates signals from satellite constellations, and then sends these timestamps to the to the Raspberry Pi via two signals, UART, which contains the actual time, and a pulse via Pulse Per Second (PPS) which allows our system to know when the timestamp was received, so the system knows what actual timestamp to use as there is a slight delay between the GNSS Module and the Processor.

The benefit of choosing the Raspberry Pi ecosystem is that the NEO-M8T seats directly on top the 40 pins on the board, which makes integration seamless[5].

Pinout of the Raspberry Pi Model 3:

<img width="608" height="334" alt="image" src="https://github.com/user-attachments/assets/c4d8e9ac-40ac-4b6a-b073-0057e9ddb7e1" />

<img width="583" height="689" alt="image" src="https://github.com/user-attachments/assets/e1745692-a149-47e2-8f89-208ad4800569" />

The NEO-M8T connects to the Processor as such:

<img width="787" height="565" alt="image" src="https://github.com/user-attachments/assets/172d8f90-9de5-41e1-ad00-ff9f0cefcbfa" />

As can be seen, the corresponding Rx and Tx, and the pins for PPS emission and reception are directly aligned.

The pins being used are:
- **GPIO 14 (Physical Pin 8) for UART Tx to the NEO-8MT**
- **GPIO 15 (Physical Pin 10) for UART Rx from the NEO-8MT**
- **GPIO 18 (Physical Pin 12) for PPS from the NEO-M8T**

### UART Protocol
The message received in the GPIO 10 pin will be 92 bytes long and will contain UTC Day, Hour, Minute, and Second. Along with error flags to represent possible issues. More detail on UART is available in the GNSS Subsystem. How the system uses the received timestamp will be in the Clock Synch Subsystem.  

### PPS
The PPS signal generated by the NEO-M8T provides a precise timing reference to the Raspberry Pi. The processor receives this signal through a GPIO configured for PPS input. The corresponding UTC timestamp is received separately through UART. Chrony utilizes both sources of information to synchronize and discipline the system clock. By using PPS as the precise timing reference and UART to provide the corresponding time information, Chrony can minimize the timing uncertainty associated with serial communication latency. More detail on the synchronization process can be found in the Clock Synchronization Subsystem.

### UART and PPS Verification Plan[6]

| Interface | Testing Method | Command / Procedure | Expected Result |
|---|---|---|---|
| UART | Verify serial port availability | `ls -l /dev/serial0` | Serial device is present and accessible. |
| UART | Verify GNSS data reception | `sudo timeout 10 cat /dev/serial0` | GNSS messages are received from the NEO-M8T. |
| UART | Verify UBX binary data (if applicable) | `sudo timeout 10 cat /dev/serial0 \| xxd -g 1` | Incoming binary data can be observed and decoded. |
| PPS | Verify PPS device availability | `ls /dev/pps*` | `/dev/pps0` is present. |
| PPS | Verify pulse detection | `sudo ppstest /dev/pps0` | Successive PPS pulses are detected approximately one second apart. |
| Chrony Integration | Verify time sources | `chronyc sources -v` | GNSS and PPS sources are recognized by Chrony. |
| Chrony Integration | Verify system synchronization | `chronyc tracking` | Chrony reports synchronization status and system clock statistics. |


### **Holdover Subsystem Interface**
The Holdover subsystem will be connected to the Raspberry Pi via GPIO Pins 6 and 13. These pins will allow the processor to discipline the Holdover and receive the current time the oscillator is disciplined to. The protocol of how the processor disciplines the Holdover will be found in the Clock Synch and Holdover Subsystems. 
(Much more detail will be added here later)

### **Power Supply Subsystem Interface**
The Power Supply Subsystem will be directly routed to the 5 V pins on the Raspberry Pi 3's GPIO pins. This is so that the final form of the system can be permanent, as micro usb is not suitable for long-term power. However, since we are routing power to those pins, we are bypassing the safeties built into the Raspberry Pi. As such, there will be new hardware introduced to cover these new vulnerabilities such as breakers and voltage regulators to protect against fluctuations, and over voltage events. More detail will be in the Power Supply Subsystem. (Much more detail will be added here later)


### **Buildable Schematic**
<img width="563" height="308" alt="image" src="https://github.com/user-attachments/assets/f89dab32-2f8c-493a-9e6f-a8ff57fd3fbf" />

To realize the above schematic, the system will utilize a Perfboard. The architecture will work like this: The base of the system will be the Raspberry Pi 3 Model B, with the NEO-M8T Raspberry Pi Hat sitting on top, like this:

<img width="285" height="167" alt="image" src="https://github.com/user-attachments/assets/480563f1-164a-48bc-8183-eaa194a4c405" />

Once the NEO-M8T is mounted, we will use a 2 by 20 GPIO Header mounted on the NEO-M8T. This is to ensure the mechanical soundness of the design. Once that is mounted, the prototype board will be mounted on the header. The prototype board allows the system to have external modules to have a permanently fixed location.

The final product should look like this, with the NEO-M8T underneath:
<img width="448" height="313" alt="image" src="https://github.com/user-attachments/assets/62a2886b-7398-44d4-8755-6bb713943c02" />

(Since we will most likely be changing this to a PCB, the buildable schematic section will be overhauled. Also more detail will be added, but this change is very short notice, it will be in the rebuttal. However, the protoboard method is valid, and would most likely work fine)

### **BOM (Bill of Materials)**


| Component | Raspberry Pi 3 Model B | Protomate for Raspberry Pi |32 GB SD Card|
| --- | --- | --- |---|
| Manufacturer | Raspberry Pi | PiHut| Raspberry Pi|
|  |  |  | |
| Distributor | CanaKit | PiHut |Canakit|
| Dist. Part # |N/A | 106566 |SD-032GB-PI|
| Quantity | x1  | x1  | x1|
| Price | 35$ | 3.79$ |24.95$|
| URL | https://www.canakit.com/raspberry-pi-3-model-b.html?cid=usd&src=raspberrypi | https://thepihut.com/products/perfmate-for-raspberry-pi |https://www.canakit.com/Common/System/Cart.aspx|
| Total Cost: |     | 63.74$ ||

### **Analysis**

| Constraint | Design Fulfillment | Evidence / Justification |
|---|---|---|
| Shall be within the Raspberry Pi ecosystem and have a standard 40-pin GPIO layout | Satisfied | The Raspberry Pi 3 Model B provides a standard 40-pin GPIO header, allowing direct integration with the Waveshare NEO-M8T GNSS HAT and external hardware. |
| Shall be able to run Raspberry Pi OS Lite | Satisfied | The Raspberry Pi 3 Model B supports Raspberry Pi OS Lite, providing the operating environment necessary to host the Network Time Server software. |
| Shall be able to process UART, serial communication, and PPS | Satisfied | The Raspberry Pi provides hardware UART functionality through GPIO 14 and GPIO 15. Its GPIO interface also supports external interrupt detection for receiving PPS signals. |
| Shall be relatively inexpensive | Satisfied | The Raspberry Pi 3 Model B costs approximately $35, while the prototyping board costs $3.79 , and the SD Card costs

24.95$, resulting in an estimated hardware cost of $63.74, excluding additional peripherals. |
| Shall support the required processing and communication workload | Expected to be satisfied | The Raspberry Pi 3 Model B provides a quad-core processor and sufficient resources to operate the proposed time synchronization and network services. Final performance will require system-level testing. |


### **References**       
[1]A. Negi, “Raspberry Pi 3 B+ Pinout With GPIO Functions, Schematic and Specs in Detail.” https://www.etechnophiles.com/raspberry-pi-3-b-pinout-with-gpio-functions-schematic-and-specs-in-detail/ (accessed Nov. 26, 2026).

[2]Raspberry Pi, “Raspberry Pi Documentation - Getting Started,” www.raspberrypi.com. https://www.raspberrypi.com/documentation/computers/getting-started.html (accessed Nov. 27, 2026).

[3]Raspberry Pi, “Raspberry Pi Documentation - Raspberry Pi Hardware,” www.raspberrypi.com. https://www.raspberrypi.com/documentation/computers/raspberry-pi.html (accessed Nov. 26, 2026).

[4]Raspberry Pi, “Raspberry Pi Documentation - Raspberry Pi Hardware,” www.raspberrypi.com. https://www.raspberrypi.com/documentation/computers/raspberry-pi.html (accessed Nov. 27, 2026).

[5]Waveshare, “NEO-M8T GNSS TIMING HAT for Raspberry Pi,” Waveshare. https://www.waveshare.com/neo-m8t-gnss-timing-hat.htm (accessed Nov. 27, 2026).

[6]R. Giometti, “PPS - Pulse per Second,” The Linux Kernel Documentation. Accessed: Dec. 03, 2026. [Online]. Available: https://www.kernel.org/doc/html/next/driver-api/pps.html
