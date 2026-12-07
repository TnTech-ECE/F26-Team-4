# The Holdover Oscillator - Detailed Design

## Specifications and Constraints
The Holdover Oscillator will:
- HOS1: Maintain a holdover accuracy of at most 50 μs per day
- HOS2: Communicate with the Raspberry Pi 3b hardware
- HOS3: Interact with Chrony to provide a hardware clock signal
- HOS4: Be comparatively inexpensive to be available to a broader range of people and organizations

## Overview
The oscillator subsystem is vital in the operation of the time server by allowing the overall system to maintain accurate time in the event of total signal loss and allowing a tighter accuracy between other subsystem signals, such as the GPS time. The oscillator accomplishes this by providing a reference signal at a known frequency. An ideal oscillator will have a low short term stability, which is how much the frequency will drift in a short amount of time. As well as a low frequency stability, which represents how much the oscillator will drift from its known frequency due to external factors such as temperature.   

The type of oscillator is vital in it's long term stability and accuracy, the oscillator frequency variance and accuracy are commonly measured in Parts Per Million (PPM) or Parts Per Billion (PPB). As they tend to be among the most accurate we will be using a crystal oscillator, but among the crystal oscillators there are three common types, along with common frequency stability values[^1]:
- A standard Crystal Oscillator (XO), with a typical frequency stability of +/-25 ppm to +/-100 ppm
- A Temperature Compensated Crystal Oscillator (TCXO), with a typical frequency stabilty of <+/-2ppm
- An Oven Compensated Crystal Oscillator (OCXO), with a typical frequency stability of <+/-500 ppb or <+/-0.5ppm

Given the precision based nature of the project, we opted to use an OCXO to improve our system holdover and to help ensure an high accuracy to UTC. 

## Market Oscillator Survey

Looking at a handful of the available OCXOs on the market, we can compare a few key parameters:

| Oscillator Pt. #                | Frequency | Short Term Stability | Freq. Stability | Max Power | Cost    | Wave   | Score   |
| ------------------------------- | --------- | -------------------- | --------------- | --------- | ------- | ------ | ------- |
| AOCJ3A-10.000MHZ[^2]            | 10 MHz    | 0.1 ppb/s            | 5 ppb           | 3.6 W     | $132.97 | CMOS   | 27.406  |
| AOCJY-40.000MHZ-E-SW[^3]        | 40 MHz    | *0.1 ppb/s*          | 10 ppb          | 3.6 W     | $141.53 | Sine   | -24.306 |
| 1380100-004[^4]                 | 20 MHz    | 0.01 ppb/s           | 10 ppb          | 2.5 W     | $97.65  | HCMOS  | 4.470   |
| OH2095TSE-010.0M[^5]            | 10 MHz    | 0.01 ppb/s           | 3 ppb           | 3.5 W     | $142.61 | CMOS   | 55.478  |
| NA-10M-2503[^6]                 | 10 MHz    | 0.05 ppb/s           | 3 ppb           | 4.2 W     | $95.43  | Sine   | 53.714  |
| OH4610LF-025.0M[^7]             | 25 MHz    | 0.05 ppb/s           | 10 ppb          | 2.2 W     | $59.55  | LVCMOS | 11.090  |
| 222-OH200-61003CF-024.0M-ND[^8] | 24 MHz    | *0.05 ppb/s*         | 5 ppb           | 3.8 W     | $95.96  | CMOS   | 37.808  |

*Product Data Sheets don't provide Short Term Stability Values, Values provided are rough estimates*

*Cost values are as of December 2026

Frequency and wave type don't count towards the overall score but are included for reference.
Scores are calculated via the following formula (dropping units, as each column has the same set):

$$
\text{Score}=150-100*\text{Short Term Stability}-10*\text{Freq. Stability}-10*\text{Max Power}-\frac{1}{5}*\text{Cost}
$$

With these scores in mind, the OH2095TSE-010.0M Oscillator is a good fit for the parameters we need. It does hover close to the budget we have set for this subsystem, but doesn't exceed it. If, for whatever reason, we need to cut down the budget of this subsystem, the second highest score (the OH4610LF-025.0M) offers somewhat comparable specifications for a lower cost.

## Hardware/Software Interactions

The Oscillator will have a minimum of two connections, one to the processor, and one to the power supply. The OCXO we selected has the capability to read temperature data and to read the temperature compensation parameters through an IIC connection[^5], so another connection to the controller will be necessary.

As it has an active heating element, the OCXO will need a strong connection to the power supply, with a nominal voltage specification of 3.3 V and a maximum current specification of 1000 mA during warm up and 300 mA at steady state[^5]. The power supply will need to be able to accommodate these specifications to ensure proper operation. 

The Oscillator will be able to communicate to the Raspberry Pi through a GPIO pin where it can interpret the signal as a hardware clock source using a software configuration layer. The source can then be configured in Chrony to synchronize with the rest of the time sources. It is worth noting that the Oscillator in this configuration needs  to be aligned to time proper time stamps (Provided by the other time sources) to ensure accuracy. For more information on this, view the clock synchronization subsystem

The Oscillator will physically be housed inside the enclosure, mounted on top of the protoboard as described in the processor subsystem and connected through soldered connections (alternatively, we may end up using a PCB, which would cut a bit of the bulk of the physical connection). 


Something to be further explored (in capstone 2)is tuning/compensation of the Oscillator using software, it is entirely possible that Chrony has the capability to do this, but it may also need an alternative program such as gpsd. However, given the nature of the oscillator we selected a custom software solution may be required to properly read the thermal information and compensate for the thermal drift associated.

Hardware Block Diagram:


![Craft Box](https://github.com/TnTech-ECE/F26-Team-4/blob/main/Reports/figures/Hardware%20Diagram%20-%20OSC.drawio.svg?raw=true)

## Analysis

### Determining Holdover Performance (HOS1)

Using the approximation[^9]:

$$
T(t)=\frac{1}{2}At^2+E_tt+ε(t)
$$

Where:
- A is the linear aging rate
- Et is the offset expected due to temperature variations
- ε(t) is the error term for this model

For the oscillator we've selected:
- The aging rate is +/- 0.5 ppb per day
- The temperature Stability without compensation is +/- 3.00 ppb over a temperature range -40°C~+95°C or with thermal compensation +/- 0.3 ppb

Plugging these values in, noting that the error term cannot be properly estimated without real data, with a t value of 1 we get an approximate uncompensated drift of 7.5 * 10^-10 days or 280.8 μs per day or 47.52 μs per day with compensation. Reducing this error is possible through a few techniques involving Digital Signal Processing techniques[^10], usage of these techniques will be explored during the break or in capstone 2. The compensated time value does meet specifications but does not account all sources for real world error and may require more correction.

### Communication with the Raspberry Pi 3 (HOS2)

As explored in the Hardware/software interactions, the communication between the Pi and the Oscillator are handled by a GPIO input and an IIC connection.

### Interactions with Chrony (HOS3)

The Oscillator input can be configured as a refclock by a PPS input with a set rate of 10 MHz[^11] with a configuration of:

```
refclock PPS /dev/pps0/ rate 10000000 local
```

in the chrony.conf file. This will allow the Oscillator subsystem to communicate with Chrony, satisfying this requirement.


## Bill of Materials

| Item                | Part Name                    | Description                                  | Quanity | Cost Per Item (Estimate) |
| ------------------- | ---------------------------- | -------------------------------------------- | ------- | ------------------------ |
| External Oscillator | OH2095TSE-010.0M (OCXO) [^5] | A device to keep highly accurate system time | 1       | $142.61                  |
|                     |                              |                                              | Total:  | $142.61                  |


## References

[^1]:Anand, Ankur, “Oscillators: Key Parameters and Specifications.” June 14, 2021. Accessed: Nov. 09, 2026. [Online]. Available: https://www.ti.com/content/dam/videos/external-videos/en-us/7/3816841626001/6219032061001.mp4/subassets/clocks-and-timing-oscillator-key-parameters-specifications-presentation-quiz.pdf]:

[^2]:"Mouser AOCJY3A-10.000MHZ OCXO Oscillator” Accessed: Dec. 04, 2026. [Online]. Available: https://www.mouser.com/en/ProductDetail/ABRACON/AOCJY3A-10.000MHZ?qs=E5sDuDyvt8TCnu4WKn79lg%3D%3D

[^3]:“Mouser AOCJY-1=40.000MHZ-E-SW OCXO Oscillator” Accessed: Dec. 04, 2026. [Online]. Available: https://www.mouser.com/en/ProductDetail/ABRACON/AOCJY-40.000MHZ-E-SW?qs=EnJ2IFj88Ww7VVUrvdrJ5A%3D%3D

[^4]:“Mouser 1380100-004 OCXO Oscillator” Accessed: Dec. 04, 2026. [Online]. Available: https://www.mouser.com/en/ProductDetail/CTS-Electronic-Components/1380100-004?qs=EU6FO9ffTwdwSb7wON%252Bjyg%3D%3D

[^5]:“Products Detail Connor Winfield | digikey.com,” digikey.com. Accessed: Dec. 04, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/connor-winfield/OH2095TSE-010-0M/24617018

[^6]:“Products Detail Taitien 10M | digikey.com,” digikey.com. Accessed: Dec. 04, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/taitien/NA-10M-2503/6126536?s=N4IgjCBcoGwJxVAYygMwIYBsDOBTANCAPZQDaIALGGABxwDsIAuoQA4AuUIAyuwE4BLAHYBzEAF9CtAMyIQKSBhwFiZENJpgY0gEzM2nSD37CxkkDuka5CpXkIlI5KwFYADHDf6QHLr0GiEoQAtHrQ8lD8AK4qjuQIhC7M4ilAA

[^7]:“Products Detail Connor Winfield | digikey.com,” digikey.com. Accessed: Dec. 04, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/connor-winfield/OH4610LF-025-0M/5641634?s=N4IgjCBcoGwJxVAYygMwIYBsDOBTANCAPZQDaIALGGABxwDsIAuoQA4AuUIAyuwE4BLAHYBzEAF9CtAMyIQKSBhwFiZENJpgY0gEzM2nSD37CxkkDuka5CpXkIlI5KwFYADHDf6QHLr0GiEoQAtHrQ8lD8AK4qjuQIhC7M4ilAA

[^8]:“Products Detail Connor Winfield | digikey.com,” digikey.com. Accessed: Dec. 04, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/connor-winfield/OH200-61003CF-024-0M/15291389?s=N4IgTCBcDa5mBaA8gCTABnQgbARkwMwDCAYgumACwB06AsggHIAiIAugL5A

[^9]:Vectron International, “Holdover Oscillators (OX-203 Series),” Vectron International, Hudson, NH 03051, Application Note, Apr. 2023. Accessed: Dec. 04, 2026. [Online]. Available: https://ww1.microchip.com/downloads/aemDocuments/documents/VOP/ApplicationNotes/ApplicationNotes/Holdover+Oscillators.pdf

[^10]:U. Kumar, “Lowering the Total Cost of Timing With the Increased Reliability of IC-based OCXOs,” Rakon Limited, White Paper, June 2016. Accessed: Dec. 04, 2026. [Online]. Available: https://www.rakon.com/hubfs/Files/Technical%20Documents/Lowering%20Total%20Cost%20of%20Ownership%20with%20Increased%20Reliability%20IC%20OCXOs.pdf

[^11]:“Chrony – Chrony.Conf(5),” _Chrony-project.org_, 2016. https://chrony-project.org/doc/latest/chrony.conf.html (accessed Dec. 04, 2026).
