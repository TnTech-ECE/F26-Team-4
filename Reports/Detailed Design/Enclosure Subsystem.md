# Enclosure - Detailed Design

## Specifications and Constraints

The Enclosure will:
- ES1: Store all parts in an organized way (unless otherwise specified)
- ES2: Provide proper mounting points for contained components where necessary 
- ES3: Supply adequate cooling for the contained components
- ES4: Provide access to the system's ports
- ES5: Be available to a broad range of people and organizations

## Overview

The Enclosure subsystem is going to be where every other subsystem *with the exception of parts of power and the antenna*. Throughout this report we'll be viewing two potential solutions, being a custom 3D modelled and printed enclosure, and an off the shelf box with various modifications. For this we'll be considering a few characteristics as defined by our constraints.

## Physical Layout of Subsystems

(this section is most likely to change as we continue development of the project)
More of the physical considerations and actual layouts for the Raspberry Pi, NEO-M8T, and the oscillator are included in the processor subsystem detailed design. Below shows a, very oversimplified, block diagram of the side profile for the various subsystems:


![Hardware Layout Diagram](https://github.com/TnTech-ECE/F26-Team-4/blob/main/Reports/figures/Hardware%20Diagram%20-%20OSC.drawio.svg?raw=true)

Throwing all the, so far, chosen components into a 3D model, we can view everything in a much more concise way, using 3D models found online alongside specifications found in the product data sheets[^1][^2][^3][^4]

![3D Modeled Layout](https://github.com/TnTech-ECE/F26-Team-4/blob/main/Reports/figures/Layout.png?raw=true)

It is important to note that components for the power subsystem have yet to be selected, and as such will be represented as a black box until they are. With a layout somewhat selected, we can continue to discuss other important parameters.

## Thermal Considerations

The various components involved in this build have thermal characteristics that need to be kept in mind, mainly the heat each component will radiate and how much heat each component can withstand before impacting performance. As most of this information is either unknown, or ambiguous we will be analyzing the thermal recommendations for each component

| Component/Subsystem  | Maximum (recommended) temperature | Cooling solution suggested               |
| -------------------- | --------------------------------- | ---------------------------------------- |
| The Processer[^5]    | 80-85°C                           | Heat Dissopated through the PCB, passive |
| The Oscillator[^4]   | 95°C                              | None Provided/Passive                    |
| GNSS Module[^3]      | 85°C                              | None Provided/Passive                    |
| Power Subsystem(TBA) | N/A                               | N/A                                      |
As none of these components require an active cooling solution individually, there shouldn't be much of a need for one in the enclosure as long as there's adequate air flow. However, the option to add a fan to increase cooling will be included in the design should it be necessary to guarantee thermal sufficiency. For this purpose, I suggest one of adafruit's available fans[^10] due to its compact form factor and compatibility with the raspberry pie.
 
For a 3D modeled/printed solution these findings mean that the material used must be resilient to temperatures of at most 85°C. As such, should a 3D printed enclosure be made, it cannot be PLA but should be PETG or some other heat resistant material.[^6][^7]

Similarly, for an off the shelf solution, we must ensure the material can withstand temperatures up to 85°C.

## A Commercial Solution

Knowing vaguely what thermal and spatial characteristics we need (Until we have actual power components this is still a little vague and almost definitely subject to change once those components are chosen), we can look at what is already available on the market. For around $8.99, an ABS box of 200mm x 120mm x 75 mm (pictured below) can be purchased[^8].

![Craft Box](https://github.com/TnTech-ECE/F26-Team-4/blob/main/Reports/figures/Craft%20Boxjpg.jpg?raw=true)

Being made of ABS, it guarantees adequate thermal resistance to the enclosed parts and it's sufficiently large enough to house all of the components with room to spare. The downsides of this method is the amount of modification needed to get the  airflow, IO, and mounting we need. Other than that it's a readily available source at a decently low cost. making it a good option for this build.

## 3D Modeled/Printed Solution

(Forgive me, but until I have actual components for the power subsystem there will not be a model shown here. This will be a task for the break/start of capstone 2)

For a 3D printed enclosure, there's a guarantee of combatable IO, mounting, and cooling requirements. The downsides of this method include the time required to print (and model in this case as that hasn't been done yet), the material required to print potentially being more expensive than the commercial enclosure.

## Bill of Materials

| Item                              | Part Name                             | Description                 | Quanity | Cost Per Item (Estimate) |
| --------------------------------- | ------------------------------------- | --------------------------- | ------- | ------------------------ |
| (A) Junction Box [^8]             | Zulkit Project Box (200 x 120 x 75mm) | Just a really cool box      | 1       | $8.99                    |
| (B) 3D Printed Box / Filament[^9] | Overature PETG Filament               | Filament to print the box   | 1       | $14.99                   |
| Compact Fan[^10]                  | AdaFruit 3368                         | For ventilation and cooling | 1       | $3.50                    |
|                                   |                                       |                             | Total:  | A) $12.49                |
|                                   |                                       |                             |         | B) $18.49                |
## Analysis

As either solution will work to satisfy all the requirements and given the modular nature of this project, I propose giving the option to the end user to choose which solution to use. (This might also change as we go along, but for now it'll stay). 

## References

[^1]:Thingiverse.com, “Raspberry Pi 3 Reference Design Model B Rpi Raspberrypi,” _Thingiverse - The community for Open Hardware_. https://www.thingiverse.com/thing:1701186 (accessed Dec. 04, 2026).

[^2]:The Pi Hut, “ProtoMate for Raspberry Pi,” _The Pi Hut_. https://thepihut.com/products/protomate-for-raspberry-pi (accessed Dec. 04, 2026).

[^3]:Waveshare, “NEO-M8T GNSS TIMING HAT for Raspberry Pi,” Waveshare. [https://www.waveshare.com/neo-m8t-gnss-timing-hat.htm](https://www.waveshare.com/neo-m8t-gnss-timing-hat.htm) (accessed Dec. 04, 2026).

[^4]:Products Detail Connor Winfield | digikey.com,” digikey.com. Accessed: Dec. 04, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/connor-winfield/OH2095TSE-010-0M/24617018

[^5]:Raspberry Pi, “Raspberry Pi Documentation - Raspberry Pi Hardware,” _www.raspberrypi.com_. https://www.raspberrypi.com/documentation/computers/raspberry-pi.html (accessed Dec. 04, 2026).

[^6]:Creality, “Ultimate Guide to Heat-Resistant 3D Printing Materials,” _Creality.com_, July 29, 2025. https://www.creality.com/blog/heat-resistant-3d-printing-materials-guide (accessed Dec. 04, 2026).

[^7]:Shabbir, “What Temperature Can PLA Withstand(+ How to Strengthen),” _makershop.co_, Dec. 14, 2021. https://makershop.co/what-temperature-can-pla-withstand/ (accessed Dec. 04, 2026).

[^8]:Amazon.com, “Junction Box, Zulkit Project Box IP65 Waterproof Outdoor Box ABS Plastic Electrical Boxes Electronic Enclosure Black 7.9 X 4.7 X 2.95 Inch (200 X 120 X 75Mm),” _Amazon.com_. https://www.amazon.com/Zulkit-Waterproof-Electronic-Junction-Enclosure/dp/B07RSSRYVC (accessed Dec. 04, 2026).

[^9]:Overture 3D, “High Speed PETG Filament 1.75Mm - Tough & Easy 1Kg Spool,” _Overture 3D_. https://overture3d.com/products/overture-high-speed-petg (accessed Dec. 04, 2026).

[^10]:“Products Detail Adafruit Industries | digikey.com,” digikey.com. Accessed: Dec. 4, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/adafruit-industries-llc/3368/6680553
