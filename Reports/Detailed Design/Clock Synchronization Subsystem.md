# Clock Synchronization


## Specifications And Constraints
Multisource Reception: The subsystem shall receive inputs from all required sources, including GPS/GNSS, Radio, Oscillator, and Internet sources
Preference Assignment: The Subsystem shall dynamically assign preferences within Chrony so that each source is given priority in terms of general reliability.
Validation Checks and Confirmation:  The subsystem shall verify received input, and ensure their accuracy within 0.1 ms of UTC while preferring GNSS.
Integration: The Subsystem shall interface with all relevant Subsystems.
Standards Compliance: This subsystem shall utilize NTPv4, as specified in RFC 5905, for network based time synchronization and acquisition.


## General Function:
This subsystem is designed to be that which controls the time source validation and preparation for client communication.  It will receive incoming signals, and let Chrony validate them, take those validations, apply the desired hierarchy, and then receive incoming signals again and send them on to the Client Communication Subsystem.


### Inputs
This subsystem with receive the following signals:
- GNSS
- Radio such as WWVB
- NIST
- Oscillator Inputs

### Outputs
This subsystem will have one primary output, and one secondary output:
Primary:  A flag declaring that Chrony is prepared
Secondary:  A calculation of delay given by the various computations and processes in the Chrony Daemon and Python Script


### Chrony Operations:
This project operates via the Chrony program, which is an implementation of Network Time Protocol (NTP). It serves to synchronize various clock sources including GNSS and NTP servers. It also, in this project, serves as a NTP server and time provider [2], [3].

There are two halves to the Chrony program, Chronyd (Chrony Daemon) and Chronyc (Chrony command line).  The Daemon handles the actual synchronization and computation elements, while the Command Line allows for interface and communication with the Daemon [1], [3].

### Python Script:
A python script will run alongside Chrony. It will operate under a "measure twice and cut once" methodology, wherein it will read Chrony's validity declarations, assign source preferences, read source validity again, and then return a flag declaring Chrony ready.

It will operate using Chronyc, and will receive Chronyd's declarations of valid or invalid clocks with the "chronyc sources" command, modified to be "chronyc -n -c sources", which disables hostname resolution and outputs a CSV format [1].

This command will return several data points, most notably, the source states [1], [4]:
- "*" ; The current primary source for synchronization.
- "+" ; A source used to clarify and refine the * source.
- "-" ; Acceptable yet excluded sources
- "?" ; Indicates a source that has lost connection, or whose ppackets have failed a validation test
- "x" ; A source that is determined to be inconsistent with the other clocks
- "~" ; A source that is far too variable to use.

Of these states, *, +, and - indicate valid sources, while ?, x, and ~ are invalid.

Chrony determines validity via the following formula:
///Have not yet added this formula, will add formulas for Chrony's source validation process

From this output, the script will interpret and determine which sources are valid, and will flag each source accordingly.  The script will then run, assigning preference using the "prefer" command, and setting the remaining valid sources as ready to combine with the "combielimit" command.  Those sources that are invalid are excluded automatically by Chrony [1], [2].


The hierarchy is as follows:

$$
T_{\text{output}}(t) =
\begin{cases}
T_{\text{GNSS}}(t), & V_{\text{GNSS}} = 1 \\
T_{\text{NIST}}(t), & V_{\text{GNSS}} = 0,\ V_{\text{NIST}} = 1 \\
T_{\text{WWVB}}(t), & V_{\text{GNSS}} = V_{\text{NIST}} = 0,\ V_{\text{WWVB}} = 1 \\
T_{\text{holdover}}(t), & \text{Otherwise}
\end{cases}
$$

$V_n$ = validity of source n.


Then, the script will read chrony's validation declarations once more, and if the states are consistent, then it will set a flag indicating that chrony is ready.

Additionally, the user will be able to make the script time itself so as to determine any offset it is introducing.
 
| Command | Function | Application |
|---|---|---|
| `chronyc -n -c sources` | Retrieves source states in CSV format without hostname resolution. | Allows the Python script to determine source eligibility. [1] |
| `chronyc -n -c selectdata` | Retrieves detailed source selection information. | Provides additional information regarding sources selection. [1] |
| `chronyc -n -c sourcestats` | Retrieves statistical information for each time source. | Allows viewing of source offset, frequency, and variability. [1] |
| `chronyc selectopts X +prefer` | Assigns preferred status to a source. | Gives priority to the highest-ranking eligible source. [1] |
| `chronyc selectopts X -prefer` | Removes preferred status from a source. | Allows preference to be reassigned according to the hierarchy. [1] |
| `chronyc selectopts X +noselect` | Excludes a source from synchronization. | Prevents the use of a source with an external integrity warning. [1] |
| `chronyc selectopts X -noselect` | Removes the explicit exclusion of a source. | Allows a previously excluded source to be reconsidered. [1] |
| `chronyc activity` | Reports the number of online and offline sources. | Provides additional source availability information. [1] |

//The following pseudocode will be expanded in the future into true python code

BEGIN

    Init source hierarchy
        1. GNSS
        2. NIST
        3. WWVB
        4. Oscillator / Holdover

    Init recovery counters
    Init Chrony interface
    Init supervisory interval
    Init execution timing option

    Set readiness flag = FALSE

    WHIle supervisor is running DO

        IF execution timing is enabled THEN
            RECORD start time
        END IF


        // First Measurement

        Retrieve source states from Chrony
        Retreive synchronization statistics from Chrony

        IF communication with Chrony fails THEN

            Clear readiness flag
            Report communication error
            Wait until next supervisory interval
            Continue

        END IF

        FOR Each time source DO

            IF source state is *, +, or - THEN
                Mark source as eligible
            ELSE
                Mark source as ineligible
            END IF

            IF external integrity warning exists THEN
                Mark source as ineligible
                Exclude source from synchronization
            END IF

        END FOR


        // Source Preference Assignment, with stability of a source prioritized

        ID eligible sources
        ID stable sources using recovery counters

        IF stable sources exist THEN
            candidates = stable sources
        ELSE
            candidates = eligible sources
        END IF

        IF candidates exist THEN

            Determine highest available priority

            Select all candidates of that priority
                as preferred sources

        ELSE

            preferred sources = empty

        END IF

        IF source preference policy has changed THEN

            Remove preference from nonpreferred sources

            Assign preference to preferred sources

            Request Chrony source reselection

        END IF

        Allow Chrony to perform source selection
            and source combining


        // Second Measurement

        Retrieve updated source states from Chrony
        Retrieve updated synchronization statistics

        IF communication with Chrony fails THEN

            Clear readiness flag
            Report communication error

        ELSE IF a synchronization source is selected THEN

            IF selected source is consistent
                with assigned preference policy & selected source remains eligible
                & synchronization statistics are acceptable THEN

                Set readiness flag = TRUE

            ELSE

                Clear readiness flag
                Report synchronization warning

            END IF

        ELSE

            Enter or Continue holdover operation

            Clear readiness flag
            Report holdover status

        END IF


        // Reporting

        Report current synchronization source
        Report source eligibility
        Report readiness flag
        Report estimated clock offset
        Report synchronization statistics

        IF execution timing is enabled THEN

            Record end time

            execution time = end time - start time

            Report execution time

        END IF

        WAIT until next supervisory interval

    END WHILE

END

### Decision Block Diagram
//this will be created in the future, showing the inputs, outputs, and decision process of the script and Chrony


### Supervisor
Various system errors may result in one or all programs shutting down and failing to restart.  To alleviate this concern, a supervisor file will be implemented.  It's role will be to restart either Chrony or the Python script should either cease operation


---------------------------------------------------------------------------

## Integrations with other Subsystems:

Inputs from GNSS + Antenna, Internet connection, Oscillator

//Within the actual Raspberry Pi, there must be a way to get the various incoming signals in to Chrony.  This will be elaborated on later.

### GNSS Integration
The GNSS signals will connect to Chrony via the Raspberry Pi's GPIO pins.  Within Chrony's configuration file, chrony.conf, these will be enabled as a reference clock [2], [5].

	refclock SOCK /run/chrony.gnss.sock refid UBX noselect
	refclock PPS /dev/pps0 refid GNSS lock UBX prefer

These will recieve the GNSS input as both absolute (UBX) and PPS time sources. UBX, as absolute time, is given the noselect, which means it will be exempt from synchronization efforts.  However, the GNSS signal is attached to the UBX, meaning it apply PPS to the time codes given by PPS. Here GNSS is defaulted to "prefer" status [2]. 

Additionally, the GNSS subsystem will report it's own flags for potential errors, which ill be accounted for in the Python Script. 

And the NIST time source will be accessed via [2] 

	server time.nist.gov iburst


### Radio Receiver and Oscillator Integration
//these will be a similar process to the other sources, but will likely require extra software that I will look into over the break.  For the radio, a decoder may be necessary to turn the received data into something Chrony can use, while the Oscillator may be used as a PPS source.




## Bill of Materials
| Component | Developer | Quantity | Cost | Purpose | Source |
|---|---|---|---|---|---|
| Chrony (chronyd and chronyc) | Chrony Project | 1 | $0.00 | Time source validation and clock synchronization | [Chrony](https://chrony-project.org/) |
| Python 3 | Python Software Foundation | 1 | $0.00 | Execution of the supervisory script | [Python](https://www.python.org/) |
| Supervisord | Supervisor Project | 1 | $0.00 | Process management and automatic restart | [Supervisor](https://supervisord.org/) |
| Raspberry Pi OS Lite | Raspberry Pi | 1 | $0.00 | Operating system | [Raspberry Pi](https://www.raspberrypi.com/software/) |
| Python Supervisor | TBD | 1 | $0.00 | Source hierarchy assignment and synchronization verification | TBD |
| **Total** | | | **$0.00** | | |


## Rationalizations of Crucial Decisions
Chrony
- Chrony was chosen as the main NTP software due to it's widely regarded reliability and robustness, as well as it's suite of in built features.  
Hierarchy
- A hierarchical system for the various signals was chosen due to the fact that, by necessity of Chrony, each source cannot be the primary source [2].  
GNSS Priority
- The GNSS was given priority for a variety of reasons, primarily being at the customer's request, as well as the reliability of it as compared to other sources.  A downside to this decision is that, since the GNSS also sends it's own error signals, this source could be disabled more often than other sources.
Usage of Python Script
- The hierarchical structure requires flexibility, since each source can gain or lose validity independently of the others.  Thus, it is necessary that each should be independently assigned a status.  The downside of this is that it may create more lag in the system, thus skewing our output.
Supervisor 
- Due to this subsystem being one of the primary software subsystems, it is necessary to ensure that there is insurance against program shutdown  The downside to this is that it may increase system size and load, as well as potentially being unnecessary until it is known how stable Chrony is under duress in our system.


## Sources
 

[1] Chrony Project, “chronyc(1) Manual Page,” Chrony Documentation. Accessed: Dec. 4, 2026. [Online]. Available: https://chrony-project.org/doc/latest/chronyc.html

[2] Chrony Project, “chrony.conf(5) Manual Page,” Chrony Documentation. Accessed: Dec. 4, 2026. [Online]. Available: https://chrony-project.org/doc/latest/chrony.conf.html

[3] Chrony Project, “chronyd(8) Manual Page,” Chrony Documentation, ver. 4.9. Accessed: Dec. 4, 2026. [Online]. Available: https://chrony-project.org/doc/4.9/chronyd.html

[4] Chrony Project, “chronyc(1) Manual Page,” Chrony Documentation, ver. 3.4. Accessed: Dec. 4, 2026. [Online]. Available: https://chrony-project.org/doc/3.4/chronyc.html

[5] Chrony Project, “Configuration Examples and Accuracy.” Accessed: Dec. 4, 2026. [Online]. Available: https://chrony-project.org/examples.html
