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

An onboard RT9193-33 regulator converts the 5 V input to 3.3 V for the GNSS receiver. Waveshare documents that the HAT's continuous-mode current consumption as less than 45 mA at 5 V [3]. The active antenna will also receive power through yhe HAT's antenna-bias circuitry[4]. The active antenna operates from 3-18 V DC and has a maximum current consumption of 20 mA [5]. This give the antenna a maximum rated power consumption of 0.36 W at 18 V.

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

## 2. Specifications and Constraints

The Power Subsystem shall maintain reliable power to all hardware components during operation and temporary loss of the primary AC source. The constraints of the design are based on the requirements of the selected components, the battery's one-hour backup runtime, affordability, safety standards, and physical limitations.

### 2.1. Design Constraints and Requirements

| ID | Design Requirement | Rationale | Verification Method |
|---|---|---|---|
| PS01 | The subsystem shall provide regulated 5.1 V DC power to the Raspberry Pi. | The Raspberry Pi requires a stable 5.1 V supply for reliable operation. | Measure output voltage under operating load. |
| PS02 | The subsystem shall provide a regulated 3.3 V supply capable of supporting the OCXO's startup current. | The selected OCXO requires a 3.3 V supply and can draw up to 1 A during startup. | Verify regulator ratings and measure output voltage during startup. |
| PS03 | The subsystem shall provide sufficient power for all connected hardware during normal operation and startup. | The power supply must support the combined load without exceeding its rated capacity. | Power budget calculations and load testing. |
| PS04 | The subsystem shall provide at least one hour of backup operation following the loss of primary AC power. | The server must maintain operation during temporary power interruptions. | Conduct a timed backup runtime test. |
| PS05 | The subsystem shall automatically transfer to backup power when primary AC power is lost. | Automatic transfer prevents interruptions to the server when primary power becomes unavailable. | Simulate AC power loss and observe the transfer. |
| PS06 | The subsystem shall automatically return to primary power when AC power is restored. | Returning to primary power allows the backup battery to recharge and remain available for future outages. | Restore AC power and observe the transfer. |
| PS07 | The subsystem shall include protection against electrical faults and abnormal operating conditions. | Electrical protection helps prevent damage to connected hardware and reduces safety risks. | Inspect protection devices and verify their ratings. |
| PS08 | The subsystem shall operate within the voltage and temperature limits specified by the connected hardware manufacturers. | Operating outside manufacturer specifications can cause unreliable operation or component damage. | Review component datasheets and measure operating voltage and temperature. |

### 2.2. Selected Component Electrical Specifications

#### 2.2.1. Raspberry Pi 3 Model B

The Raspberry Pi 3 Model B's documentation identifies 5.1 V as the required supply voltage and recommends a 2.5 A Micro-USB supply [1]. The manufacturer's power documentation lists approximately 400 mA as the typical active current consumtion [2]. The actual current consumption will depend on the workload and connected components. For this design, the Raspberry Pi's 5.1 V rail will be allocated sufficient capacity to support the recommended 2.5 A supply. The GNSS HAT will also be powered from the same 5 V distribution rail, so its demand will also be considered when varifying the total load and connector capacity.

#### 2.2.2. Waveshare NEO-M8T GNSS Timing HAT

The Waveshare NEO-M8T GNSS Timing HAT connects directly to the Raspberry Pi's 40-pin GPIO header. The HAT receives 5 V supply from the Raspberry Pi's GPIO power pins and does not require an independently regulated external 5 V supply in this configuration.

Its manufacturer specifies the following electrical characteristics [3]:

| Parameter | Specification |
|---|---:|
| Supply voltage | 5 V |
| Overall continuous-mode current | Less than 45 mA at 5 V |
| GNSS receiver module current | Approximately 32 mA at 3 V |
| Onboard regulator | RT9193-33 |
| Receiver supply | 3.3 V |

The active antenna receives power from the GNSS HAT through its antenna connection which has a maximum current consumption of 20 mA, and its operating voltage range is 3-18 V DC [4], [5]. Therefore, its maximum rated power consumption is 0.36 W at 18 V.

The HAT's specified current consumption must be tested to confirm whether or not the antenna's load has already been accounted for by the manufacturer. If it is not, then the antenna's current must be added separately to the total 5 V load [3], [5].

#### 2.2.3. Connor-Winfield OH2095TSE-010.0M OCXO

The Connor-Winfield OH2095TSE-010.0M's electrical specifications are provided in the manufacturer's Bulletin Cx326 [6].

| Parameter | Manufacturer specification |
|---|---:|
| Nominal supply voltage | 3.3 V |
| Minimum supply voltage | 3.135 V |
| Maximum supply voltage | 3.465 V |
| Maximum warm-up current | 1 A |
| Maximum steady-state current | 300 mA |
| Output frequency | 10 MHz |
| Output type | CMOS |
| Operating temperature range | -40°C to +95°C |

The oscillator's power supply must support the maximum warm-up current rather than accomodating only for steady-state operation. A regulator rated for 300 mA would therefore be insufficient.

The selected regulator must also satisfy the oscillator's specified voltage range and any applicable supply-noise or ripple requirements.

The OCXO will use a dedicated 3.3 V regulated rail. Its power demand is included separately from the Raspberry Pi's 5 V rail.

#### 2.2.4. MEAN WELL DRC-40A DC UPS

The MEAN WELL DRC-40A has been selected as the subsystem's DC UPS. It accepts an AC input and provides a 13.8 V DC output while also providing battery charging and backup power functions [7].

Its relevant specifications are:

| Parameter | Manufacturer Specification |
|---|---:|
| AC input voltage | 90–264 V AC |
| Main output voltage (CH1) | 13.8 V DC |
| Main output rated current | 1.9 A |
| Battery charger output voltage (CH2) | 13.8 V DC |
| Battery charger rated current | 1 A |
| Total rated output power | 40.02 W |
| Battery low-voltage cutoff | 10 ± 0.5 V |
| Cooling | Free-air convection |
| Operating temperature | -30°C to +70°C |

The DRC-40A has a built-in battery charging and backup control circuit. During normal operation, it supplies power to the connected load while charging the backup battery. When AC power is interrupted, the connected battery supplies power to the load [7].

The DRC-40A also provides battery low-voltage protection and reverse-polarity protection through a fuse. Its battery-low signal can be used to indicate when the battery voltage falls below the specified threshold [7].

The 13.8 V output will supply the DC distribution bus. Separate regulated converters will provide the 5.1 V Raspberry Pi rail and the 3.3 V OCXO rail.

The final design must account for the fact that the battery voltage will decrease during backup operation. The downstream voltage regulators must therefore operate across the expected battery voltage range, including the DRC-40A's low-voltage cutoff range.

#### 2.2.5. Power-Sonic PS-1270 F1 Backup Battery

The Power-Sonic PS-1270 F1 has been selected as the backup battery. It is a 12 V, 7 Ah sealed lead-acid battery designed for general-purpose standby and light cyclic applications, including UPS systems [8].

Its relevant specifications are:

| Parameter | Manufacturer Specification |
|---|---:|
| Model | PS-1270 F1 |
| Battery chemistry | Sealed lead-acid (AGM) |
| Nominal voltage | 12 V |
| Nominal capacity | 7 Ah |
| Rated energy (nominal) | 84 Wh |
| 20-hour capacity | 7.0 Ah |
| 10-hour capacity | 6.53 Ah |
| 5-hour capacity | 6.05 Ah |
| 1-hour capacity | 4.27 Ah |
| Maximum initial charging current | 2.1 A |
| Float charging voltage | 13.5–13.8 V |
| Cyclic charging voltage | 14.1–14.7 V |
| Approximate weight | 1.97 kg |
| Dimensions | 151 × 65 × 94 mm |

The battery's nominal capacity is 7 Ah at the 20-hour discharge rate. Its available capacity decreases as the discharge current increases. Therefore, the 7 Ah rating cannot be treated as the amount of capacity available under every operating condition [8].

The DRC-40A provides a 13.8 V battery charging output rated at 1 A. This voltage is within the PS-1270 F1's specified float charging range, and the charger's rated current is below the battery's maximum initial charging current.

However, the PS-1270 F1 specifies a higher charging voltage for cyclic charging. The DRC-40A's charging behavior must be evaluated against the battery manufacturer's recommendations to confirm that the selected combination provides adequate recovery after an outage. Charging time and battery recovery must also be verified [7], [8].

### 2.3. Preliminary Power Budget

The preliminary power budget uses the maximum reserved supply capacity for the Raspberry Pi and the maximum warm-up current for the OCXO.

The Raspberry Pi's recommended 2.5 A supply capacity is used as a conservative allocation for the complete Pi 5 V input rail, including the HAT powered from its GPIO header. The HAT is not added a second time to this supply-capacity allocation. The OCXO's maximum warm-up current is 1 A, and its maximum steady-state current is 300 mA [6].

**Raspberry Pi 5.1 V rail:**

$$ P_{\text{Pi rail}} = V I $$

$$ P_{\text{Pi rail}} = (5.1)(2.5) $$

$$ P_{\text{Pi rail}} = 12.75\ \text{W} $$

This is a conservative reserved supply capacity, not a measured continuous consumption value [1], [2].

**OCXO 3.3 V rail during warm-up:**

$$ P_{\text{OCXO,warm-up}}=(3.3)(1.0) $$

$$ P_{\text{OCXO,warm-up}}=3.30\text{ W} $$

**OCXO 3.3 V rail during steady-state operation:**

$$ P_{\text{OCXO,steady}}=(3.3)(0.30) $$

$$ P_{\text{OCXO,steady}}=0.99\text{ W} $$

**Total preliminary reserved load during OCXO warm-up:**

$$ P_{\text{reserved}}=P_{\text{Pi rail}}+P_{\text{OCXO,warm-up}} $$

$$ P_{\text{reserved}}=12.75+3.30 $$

$$ \boxed{P_{\text{reserved}}=16.05\text{ W}} $$

The steady-state reserved load is:

$$ P_{\text{steady}}=12.75+0.99 $$

$$ \boxed{P_{\text{steady}}=13.74\text{ W}} $$

These values are preliminary maximum supply allocations. They are not intended to represent actual measured system consumption. The final load profile will be established through measurements with all selected hardware and software operating simultaneously.

The following items are not yet included as separate loads:

- Any additional timing-interface circuitry that is selected later.
- A cooling fan, if thermal testing establishes that one is necessary.
- Any additional peripherals not yet identified.

These loads must be added before the final power supply and battery are approved.

### 2.4. Backup Power Requirement and Battery Sizing

The selected backup runtime is **one hour**.

The backup system must maintain the Raspberry Pi, GNSS timing hardware, and OCXO during a loss of primary AC power. Because the OCXO is a critical timing component, it must remain powered throughout the outage rather than being disconnected to extend the battery runtime.

For preliminary sizing, the maximum reserved load is assumed to remain constant throughout the full one-hour period. This is conservative because the OCXO's current should decrease after warm-up.

The required energy at the system loads is:

$$ E_{\text{load}}=P_{\text{reserved}}t $$

$$ E_{\text{load}}=(16.05\text{ W})(1\text{ h}) $$

$$ \boxed{E_{\text{load}}=16.05\text{ Wh}} $$

The nominal battery capacity must be greater than the energy delivered to the loads because the conversion stages have losses and the battery should not be assumed to deliver its entire nameplate capacity.

Battery sizing must account for the load, usable battery capacity, temperature, aging, and discharge limitations. Final sizing must be checked against the manufacturer's discharge data for the selected battery [9], [8].

For preliminary sizing, the following assumptions are used:

| Parameter | Preliminary Value | Rationale |
|---|---:|---|
| DC conversion efficiency | 90% | Preliminary allowance for losses in the DC power path |
| Usable battery capacity | 80% | Reserves capacity for discharge limitations and operating margin |
| Design margin | 25% | Accounts for load uncertainty and small future additions |
| Required backup runtime | 1 hour | Selected system requirement |

These are engineering assumptions for preliminary sizing, not verified specifications of the selected UPS or battery.

The nominal battery energy requirement is:

$$ 
E_{\text{battery}}=
\frac{P_{\text{reserved}}t}
{\eta_{\text{DC}}f_{\text{usable}}}
(1+M)
$$

Where:

- $P_{reserved}$ is the preliminary reserved load in watts.
- $t$ is the required runtime in hours.
- $\eta_{\mathrm{DC}}$ is the assumed DC conversion efficiency.
- $f_{\mathrm{usable}}$ is the assumed usable fraction of battery capacity.
- $M$ is the design margin.

Substituting:

$$
\begin{aligned}
E_{\text{battery}} &= \frac{16.05(1)}{0.90(0.80)}(1.25) \\
&= \boxed{27.9\text{ Wh}}
\end{aligned}
$$

Therefore, the preliminary battery energy target is **at least 30 Wh of nominal battery capacity**.

The selected PS-1270 F1 has a nominal capacity of 84 Wh (12 V × 7 Ah), which exceeds the preliminary energy target [9]. However, the nominal energy rating alone does not establish that the battery will meet the one-hour runtime requirement.

The battery's available capacity depends on discharge current and cutoff voltage. The manufacturer specifies a capacity of 6.05 Ah at the 5-hour discharge rate and 4.27 Ah at the 1-hour discharge rate. The DRC-40A has a battery cutoff voltage of 10 ± 0.5 V, which must also be considered when determining the usable battery capacity [8], [9].

The approximate battery current required during backup can be estimated using:

$$ I_{\text{battery}}=\frac{P_{\text{battery}}}{V_{\text{battery}}} $$

Assuming 90% DC conversion efficiency:

$$ P_{\text{battery}}=\frac{16.05}{0.90}=17.83\text{ W} $$

At a nominal battery voltage of 12 V:

$$ I_{\text{battery}}=\frac{17.83}{12}=1.49\text{ A} $$

At the DRC-40A's nominal 10 V cutoff:

$$ I_{\text{battery}}=\frac{17.83}{10}=1.78\text{ A} $$

These values are preliminary estimates. The actual battery current will change as the battery voltage decreases and the system load changes.

The final battery runtime must be evaluated using the manufacturer's discharge information and verified through a timed test with the complete system operating under the defined workload. The battery must maintain the required output until the UPS reaches its low-voltage cutoff without causing the Raspberry Pi or OCXO to lose power.

### 2.5. Selected Backup Power Architecture

The selected backup architecture uses the MEAN WELL DRC-40A DC UPS and Power-Sonic PS-1270 F1 sealed lead-acid battery.

The DRC-40A combines the AC/DC power supply, battery charging function, and backup power control. Therefore, a separate AC/DC power supply is not required ahead of the DRC-40A.

The conceptual power path is:

<img width="392" height="902" alt="powerdiagram drawio" src="https://github.com/user-attachments/assets/1538fadf-40e7-46d0-80d9-b88ed74872d7" />

# 3. Overview of Proposed Solution

The Power Subsystem uses a DC Uninterruptible Power Supply (DC UPS) to provide continuous electrical power to the Network Time Server during interruptions to the external AC supply. The system will use this with an integrated AC-to-DC power supply, a rechargeable backup battery, and voltage regulation circuitry to distribute power to the components.

During operation, the external power source will supply the system while the DC UPS maintains the battery's charge. If the external power source is interrupted, the DC UPS will transfer the system to battery operation. The backup system is designed to support a runtime of one hour.

The Power Subsystem will provide two primary regulated supply levels:

- **5.1 V supply:** Powers the Raspberry Pi 3 Model B through its Micro-USB input. Raspberry Pi recommends a 5.1 V supply with a 2.5 A capacity for the Raspberry Pi 3 Model B [1], [2]. The GNSS Timing HAT will receive power through the Raspberry Pi's 5 V GPIO distribution rail.
- **3.3 V supply:** Powers the Connor-Winfield OH2095TSE-010.0M oven-controlled crystal oscillator (OCXO). The oscillator requires a regulated 3.3 V supply and can draw up to 1 A during startup and 300 mA during steady-state operation [6].

The Waveshare NEO-M8T GNSS Timing HAT includes voltage regulation for its GNSS receiver and has a specified continuous-current consumption of less than 45 mA at 5 V [3]. The active GNSS antenna will receive power through the HAT's antenna-bias circuitry [4], [5].

The decided-on backup battery is the Power-Sonic PS-1270 F1, a 12 V, 7 Ah sealed lead-acid battery. Its capacity is 84 Wh, which exceeds the calculated battery energy requirement of 27.9 Wh. However, the actual backup runtime must still be verified using the manufacturer's discharge specifications and a timed test with the complete system operating [7], [8], [9].

The system will use commercially available power modules and wiring connections rather than a custom power distribution PCB. This approach is intended to simplify construction, maintenance, and component replacement.

The overall design will prioritize reliable power delivery, automatic backup operation, electrical protection, and safe integration within the system enclosure. Applicable equipment safety requirements will be considered during component selection and implementation [10].

## 4. Interface with Other Subsystems

The Power Subsystem provides the electrical power required by the Processor, Clock Synchronization, and Holdover Subsystems. It must maintain the required supply voltages and current capacity during both normal operation and battery backup operation.

### 4.1. Processor Subsystem Interface

The Processor Subsystem uses a Raspberry Pi 3 Model B as the primary hardware. The Power Subsystem will provide a regulated 5.1 V supply through the Raspberry Pi's Micro-USB power input. Raspberry Pi recommends a 2.5 A power supply capacity for the Raspberry Pi 3 Model B [1], [2].

The Raspberry Pi distributes power to the connected GNSS Timing HAT through its 40-pin GPIO. The power supply must therefore account for the processor's operating requirements and the additional current drawn by connected components.

### 4.2. Clock Synchronization Subsystem Interface

The Clock Synchronization Subsystem uses a Waveshare NEO-M8T GNSS Timing HAT to receive satellite timing information. The HAT connects to the Raspberry Pi's 40-pin GPIO header and receives power from its 5 V rail [3], [4].

The HAT includes an onboard voltage regulator for the GNSS receiver and has a specified continuous-mode current consumption of less than 45 mA at 5 V [3]. The active GNSS antenna receives operating power through the HAT's antenna-bias circuit [3], [4], [5].

The Clock Synchronization Subsystem also interfaces with the Connor-Winfield OH2095TSE-010.0M OCXO. The oscillator requires a dedicated regulated 3.3 V supply, with a maximum startup current of 1 A and a steady-state current of up to 300 mA [6].

The OCXO produces a 10 MHz CMOS timing output. This output cannot connect directly to the NEO-M8T's EXTINT input because the input has a lower maximum frequency limit. Any required signal-conditioning or frequency-division circuitry must therefore be determined before connecting the OCXO to the GNSS timing hardware.

## 4.3. Holdover Subsystem Interface

The Holdover Subsystem depends on the continuous operation of the OCXO to maintain a stable timing reference when GNSS reception is unavailable.

The Power Subsystem will maintain the OCXO's regulated 3.3 V supply during normal operation and throughout the required one-hour battery backup period. The backup battery and DC UPS must therefore support the OCXO's startup and steady-state power requirements in addition to the Raspberry Pi and GNSS HAT loads [6].

The selected backup battery is the Power-Sonic PS-1270 F1, a 12 V, 7 Ah sealed lead-acid battery with a nominal capacity of 84 Wh. This exceeds the preliminary calculated battery energy requirement of 27.9 Wh. However, the nominal capacity alone does not establish that the battery will meet the one-hour runtime requirement. Actual runtime must still be verified using the manufacturer's discharge specifications, the UPS cutoff voltage, and a timed test with the complete system operating [7], [8], [9].

## 4.4. External Power and Backup Interface

The Power Subsystem receives external AC power through the integrated AC-to-DC power supply in the MEAN WELL DRC-40A DC UPS module. The DC UPS manages battery charging and provides automatic transfer to battery operation when external power is lost [7].

The DC UPS output will supply the voltage regulation and distribution circuitry required by the Processor, Clock Synchronization, and Holdover Subsystems. The backup system must maintain the required output voltages and current capacity during the transition between external power and battery operation.

## 4.5. Interface Verification

The following electrical interfaces will be verified during system integration:

- Raspberry Pi supply voltage and current capacity.
- GNSS Timing HAT supply voltage and current consumption.
- Active antenna operating voltage and antenna-bias current.
- OCXO supply voltage, startup current, and steady-state current.
- OCXO timing output compatibility with the receiving interface.
- DC UPS automatic transfer operation and output stability.
- Battery runtime under the maximum expected system load.

These tests will confirm that the Power Subsystem can supply the required electrical power without interrupting the operation of the other subsystems.

## 5. 3D Model of Custom Mechanical Components

The Power Subsystem does not require any cutom mechanical components. The design uses commercially available power management modules, battery components, and other hardware.

Since there are no custom mechanical parts, a 3D model is not necessary. Physical integration will instead be discussed in the Enclosure Subsystem.

The Raspberry Pi 3 Model B mechanical drawing and enclosure documentation may be used as references when determining mounting locations and any other related information [11], [12]. The final enclosure and mounting arrangement will be verified during system assembly and a document outlining assembly instructions will be uploaded into the GitHub.

## 6. Buildable Schematic

<img width="3500" height="2900" alt="image" src="https://github.com/user-attachments/assets/10a24efb-e9f1-42ee-af94-3d0905be80ea" />


## 7. Printed Circuit Board Layout

A custom Printed Circuit Board (PCB) is not planned for the Power Subsystem. The design will use commercially available power management modules, battery components, and voltage regulation devices connected through appropriate wiring and connectors.

This approach reduces development time, eliminates the need for custom PCB fabrication, and allows individual power components to be replaced or serviced without redesigning the entire subsystem.

The selected MEAN WELL DRC-40A DC UPS will provide the primary backup power management functionality. Additional voltage regulation circuitry will provide the required supply voltages for the Raspberry Pi 3 Model B and Connor-Winfield OH2095TSE-010.0M OCXO. The Power-Sonic PS-1270 F1 battery will provide backup energy.

## 8. Flowchart

The Power Subsystem uses the MEAN WELL DRC-40A DC UPS to maintain power to the system during interruptions to the external AC supply. The Raspberry Pi 3 Model B serves as the primary system processor and can monitor system status through software. The DRC-40A independently manages the transition between external power and battery backup.

The flowchart illustrates the expected power-monitoring process. During normal operation, the system operates from the DRC-40A's main DC output while the backup battery remains connected and charging. If external power is interrupted, the DRC-40A automatically transfers the connected loads to battery operation.

The Raspberry Pi continues operating while sufficient backup power is available. The system monitors available power-status information and checks whether the system remains within its operating requirements. If external power is restored, the DRC-40A returns to normal operation and resumes battery charging. If battery voltage reaches the UPS low-voltage cutoff, the system can no longer maintain operation.

The flowchart provides an overview of the expected power-monitoring process.

<img width="572" height="832" alt="flowchart drawio" src="https://github.com/user-attachments/assets/f00bc008-9884-4f30-a505-90c4f6671fca" />


## 9. Bill of Materials

The following table lists the components required for the Power Subsystem. 
Components belonging to other subsystems are not included in this cost total 
to avoid duplicate charges in the overall project BOM.

| Designator | Component | Manufacturer | Manufacturer Part Number | Distributor | Distributor Part Number | Qty. | Unit Price | Extended Price | Purchasing Link |
|---|---|---|---|---|---|---:|---:|---:|---|
| PS1 | DC UPS / AC-DC Power Supply | MEAN WELL | DRC-40A | DigiKey | 1866-1428-ND | 1 | $31.90 | $31.90 | [DigiKey](https://www.digikey.com/en/products/detail/mean-well-usa-inc/DRC-40A/7702893) |
| BAT1 | 12 V, 7 Ah Sealed Lead-Acid Battery | Power-Sonic | PS-1270 F1 | DigiKey | 3164-PS-1270F1-ND | 1 | $38.03 | $38.03 | [DigiKey](https://www.digikey.com/en/products/detail/power-sonic-corporation/PS-1270-F1/13577496) |
| REG1 | Adjustable DC-DC Buck Converter, 5.1 V | DFRobot | DFR1025 | DFRobot | DFR1025 | 1 | $9.90 | $9.90 | [DFRobot](https://www.dfrobot.com/product-2662.html) |
| REG2 | Multi-Output DC-DC Buck Converter (3.3 V Output Used) | DFRobot | DFR1015 | DFRobot | DFR1015 | 1 | $5.30 | $5.30 | [DFRobot](https://www.dfrobot.com/product-2599.html) |
| J1 | Grounded AC Power Cord, 18 AWG, 6 ft | Jameco ValuePro | M682-12-GY | Jameco | 173810 | 1 | $5.95 | $5.95 | [Jameco](https://www.jameco.com/z/M682-12-GY-Jameco-Valuepro-Power-Cord-6-Feet-AWG-18-3-SJT-Gray-NEMA-5-15P-to-Pigtail-Stripped-Copper-Wires-UL-CSA_173810.html) |
| J2 | USB-A to Micro-USB B Cable, 20 AWG Power Conductors | GlobTek | USBA1M2MICROB20(R) | DigiKey | 1939-1427-ND | 1 | $3.60 | $3.60 | [DigiKey](https://www.digikey.com/en/products/detail/globtek-inc/USBA1M2MICROB20-R/8598230) |
| F1 | 3 A ATO Blade Fuse | Littelfuse | 0287003.PXCN | DigiKey | F4193-ND | 1 | $0.44 | $0.44 | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0287003-PXCN/3102553) |
| F2 | 3 A ATO Blade Fuse | Littelfuse | 0287003.PXCN | DigiKey | F4193-ND | 1 | $0.44 | $0.44 | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0287003-PXCN/3102553) |
| F3 | 2 A ATO Blade Fuse | Littelfuse | 0287002.PXCN | DigiKey | F4192-ND | 1 | $0.46 | $0.46 | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0287002-PXCN/3102552) |
| FH1–FH3 | Inline ATO Fuse Holders, 16 AWG Leads | MPD | BF353 | DigiKey | BF353-ND | 3 | $4.14 | $12.42 | [DigiKey](https://www.digikey.com/en/products/detail/mpd-memory-protection-devices/BF353/8119223) |
| TB1–TB2 | 3-Position Lever Wire Connectors | WAGO | 221-413 | DigiKey | 2946-221-413-ND | 2 | $0.76 | $1.52 | [DigiKey](https://www.digikey.com/en/products/detail/wago-corporation/221-413/13549610) |
| W1 | 18 AWG Stranded Red DC Wire | CNC Tech | 1569-18-1-0500-004-1-TS | DigiKey | 1175-1569-18-1-0500-004-1-TS-DS-ND | 10 ft | $0.75/ft | $7.50 | [DigiKey](https://www.digikey.com/en/products/detail/cnc-tech/1569-18-1-0500-004-1-TS/28739620) |
| W2 | 18 AWG Stranded Black DC Wire | CNC Tech | 1569-18-1-0500-001-1-TS | DigiKey | 1175-1569-18-1-0500-001-1-TS-DS-ND | 10 ft | $0.74/ft | $7.40 | [DigiKey](https://www.digikey.com/en/products/detail/cnc-tech/1569-18-1-0500-001-1-TS/28739630) |
| BAT1-T1 | 0.187-in Fully Insulated Female Battery Terminal, Positive | 3M | FDI18-187Q | DigiKey | 3M157454-ND | 1 | $0.76 | $0.76 | [DigiKey](https://www.digikey.com/en/products/detail/3m/FDI18-187Q/5128703) |
| BAT1-T2 | 0.187-in Fully Insulated Female Battery Terminal, Negative | 3M | FDI18-187Q | DigiKey | 3M157454-ND | 1 | $0.76 | $0.76 | [DigiKey](https://www.digikey.com/en/products/detail/3m/FDI18-187Q/5128703) |

**Total Estimated Power Subsystem Cost: $126.38**

## 10. Analysis


## 11. References

[1] Raspberry Pi Ltd., “Power Supply,” *Raspberry Pi Documentation*. https://www.raspberrypi.com/documentation/computers/raspberry-pi.html

[2] Raspberry Pi Ltd., “Getting Started — Power Supply Requirements,” *Raspberry Pi Documentation*. https://www.raspberrypi.com/documentation/computers/getting-started.html

[3] Waveshare, “NEO-M8T GNSS Timing HAT,” *Product Documentation*. https://www.waveshare.com/product/raspberry-pi/hats/iot/neo-m8t-gnss-timing-hat.htm

[4] Waveshare, “NEO/LEA-XXT GNSS Timing HAT Schematic.” https://files.waveshare.com/upload/5/58/NEO-M8T_GNSS_TIMING_HAT_Sch.pdf

[5] Waveshare, “GPS External Antenna (D),” *Product Documentation*. https://www.waveshare.com/product/gps-external-antenna-d.htm

[6] Connor-Winfield Corporation, “OH20TSE & OH2095TSE Temperature Sense Enabled OCXO Modules,” Bulletin Cx326, Rev. 03, July 2, 2024. https://www.conwin.com/datasheets/cx/cx326.pdf

[7] MEAN WELL Enterprises Co., Ltd., “DRC-40 Series: 40W Single Output with Battery Charger (UPS Function),” *DRC-40 Series Datasheet*. https://www.meanwell.com/Upload/PDF/DRC-40/DRC-40-SPEC.PDF

[8] Power-Sonic Corporation, “PS-1270: 12 Volt, 7.0 Ampere-Hour Rechargeable Sealed Lead-Acid Battery,” *PS Series Datasheet*. https://www.power-sonic.com/wp-content/uploads/datasheets/ps-1270-12701.pdf

[9] ABB, “UPS Battery Systems: Battery Handbook,” section on battery sizing. https://library.e.abb.com/public/4273d7e6a4134cb3afc4bcfa288e2356/UPS%20Battery%20Systems_EN.pdf

[10] International Electrotechnical Commission, *IEC 62368-1:2023: Audio/Video, Information and Communication Technology Equipment—Part 1: Safety Requirements*, 4th ed., 2023. https://webstore.iec.ch/en/publication/69308

[11] Raspberry Pi Ltd., “Raspberry Pi 3 Model B — Mechanical Drawing and Product Information,” *Raspberry Pi Product Information Portal*. https://pip.raspberrypi.com/categories/520-raspberry-pi-3-model-b

[12] Raspberry Pi Ltd., “Raspberry Pi 3 Case,” *Product Documentation*. https://www.raspberrypi.com/products/raspberry-pi-3-case/

[13] Texas Instruments, “1µV Ultra-Low Noise 12 Vin 3.3 Vout 1-A Power Supply,” Application Report SBVA099, July 2023. https://www.ti.com/document-viewer/lit/html/sbva099
