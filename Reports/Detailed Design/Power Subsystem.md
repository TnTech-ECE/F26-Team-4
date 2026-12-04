# Power Subsystem Detailed Design Document

## 1. Function of the Subsystem

The Power Subsystem supplies electrical power to the hardware components in the Resilient and Secure Network Time Server. Since not all of the components operate at the same DC voltage, the AC power from a wall outlet must be converted and regulated before it can be distributed throughout the system. This subsystem also includes a backup battery so that if the primary power source becomes unavailable, the NTS can continue operating.

This is important to the design since the NTS is expected to provide continuous network time services. A loss in power could shut down some of the components such as the Raspberry Pi 3B, interrupt the timing hardware, or prevent network clients from accessing the server. This subsystem has been designed to prevent these interruptions by maintaining a stable power supply and supporting at least one hour of operation on backup power.

The Power Subsystem handles the path of power from the AC input from the wall outlet to the individual hardware components. This consists of power conversion, battery charging, automatic source transfer, voltage regulation, and protective measures.

### 1.1. Power Subsystem Functions

The Power Subsystem is responsible for the following operations:

- **AC/DC Power Conversion:** Converts the AC input from the wall outlet into DC power that is used by the hardware in the NTS.
- **Power Distribution:** Distributes power to the Raspberry Pi 3B, GNSS timing hardware, OCX Oscillator, and additional supporting components.
- **Backup Power:** Supplies DC power from the battery when the primary AC source is unavailable.
- **Automatic Source Transfer:** Switches between primary and backup power based on feedback with the goal of minimizing pr preventing interruptions to the system operations.
- **Voltage Regulation:** Maintains the required voltage levels of the components during operation.
- **Electrical Protection:** Protects against conditions such as overcurrent. short circuits, and undervoltage.
- **Thermal Management:** Keeps power conversion components, the battery, and other hardware within their specified operating temperature limits.

### 1.2. Components Powered by the Subsystem

The main hardware loads for the Power Subsystem would be the Raspberry Pi 3 Model B, GNSS Timing HAT, and the Oven-Controlled Crystal Oscillator (OCXO). Since each of these components have different power demands, the distribution design has to accomodate for the needs of each one. 

**Raspberry Pi 3 Model B**

The Raspberry Pi 3 Model B is the main processing platform for the NTS. It runs Raspberry Pi OS Lite along with the needed software and features: Chrony, Network Time Security (NTS), firewall services, intrusion prevention, and monitoring scripts. This is all needed for the network time services, security, and system monitoring.

The Raspberry Pi also communicates with the GNSS timing hrdware and other connected components. The related documentation specifies a 5.1 V supply through a Micro-USB connector, and it recommends a 2.5 A power supply for the Raspberry Pi 3B [1], [2]. These specifications will be used when determining the required capacity of the 5.1 V supply.

**Waveshare NEO-M8T GNSS Timing HAT**

The Waveshare NEO-M8T GNSS Timing HAT will provide satellite-derived timing information to the Processor Subsystem, and it will be connected to the Raspberry Pi 3B through the 40-pin GPIO header. This means that it will recieve its power from the Raspberry Pi's 5 V power rail.

An onboard RT9193-33 regulator converts the 5 V input to 3.3 V for the GNSS reciever. Waveshare documents that the HAT's continuous-mode current consumption as less than 45 mA at 5 V [3]. The active antenna will also receive power through yhe HAT's antenna-bias circuitry. The antenna operates from 3-18 V DC and has a maximum current consumption of 20 mA [4]. This give the antenna a maximum rated power consumption of 0.36 W at 18 V.

**Connor-Winfield OH2095TSE-010.0M OCXO**

The Connor-Winfield OH2095TSE-010.0M Oven-Controlled Crystal Oscillator was selected for the system's timing and holdover design. It produces a 10 MHz CMOS output and operates from a nominal 3.3 V supply.

The most important consideration for this hardware's power demand is the difference between its startup and normal operating current. The manufacturer specifies a maximum warm-up current of 1 A; while in steady-state, its maximum current is 300 mA [5]. Because of the startup requirement, the OCXO will have a dedicated, regulated 3.3 V supply capable of providing the required current.

### 1.3. Software-Based Subsystems and Power Consumption

The Client Communication Subsystem and the Device Security Subsystem are implemented as software on the Raspberry Pi 3 Model B. They will not require any additional power supplies or voltage rails. 

For client communication, Chrony and NTS provide authenticated network time services. The security and monitoring software includes: nftables, Fail2Ban, SQLite, Python monitoring scripts, SSH, and SCP. These services are all ran on the Raspberry Pi 3B and contribute to its power consumption through processor and network activity. The power supply must be able to support the Raspberry Pi while these services are all running. 

As for the Streamlit monitoring dashboard, it will be running on the administrator's computer rather than on the Raspberry Pi. Therefore, its power consumption is not factored into the NTS's power calculations.

### 1.4. Inputs and Outputs

**Inputs:**

- External AC power supplied from a standard wall outlet.
- DC power from the backup battery which is triggered from the AC power being unavailable.
- Electrical load demand from the connected hardware components.

**Outputs:**

- Backup power to maintain the operation of the required hardware for at least one hour.
- Regulated 3.3 V DC power for the Connor-Winfield OH2095TSE-010.0M OCXO.
- Regulated 5.1 V DC power for the Raspberry Pi 3 Model B. The GNSS HAT will receive its power through the Raspberry Pi's 5 V GPIO distribution rail.


### 1.5. Design Objectives

The main objective of this design is to provide a reliable source of power that meets the demands and requirements of the server without adding unnecessary costs or complexity. The design will focus on these objectives:

- Prevents unexpected shutdowns or resets of the Raspberry Pi 3B.
- Supplies consistent power to the GNSS timing hardware and OCXO during any AC power interruptions.
- Provides enough voltage and current during startup and normal operations.
- Supports at least one hour of operation using the backup battery.
- Protects connected hardware from electrical faults and any unsafe operating conditions.
- Switches back to the primary AC source automatically when power is restored.
