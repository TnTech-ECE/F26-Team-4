# Device Security


## Function of the Subsystem

Device security encapsulates the measures needed to protect the server from cybersecurity threats beyond incorrect timing data. It will allow our device to be safe from bad actors on its network. This subsystem acts as the filter for all incoming network traffic from the open internet and also the local networks it is providing NTP data on.   

This subsystem will employ multiple softwares to do this. NFTables will act as the server’s firewall, locking down all unnecessary ports and monitoring incoming traffic for suspicion. Fail2Ban is an intrusion prevention software capable of dynamically banning incoming IP addresses that attempt too many connections in a short time frame. SQLite will be used as the database for logs and measurements, allowing the administrators a lightweight way to monitor the function of the system.   

Incoming NTP data from upstream servers will be verified by the subsystem and then allowed into the Clock Synchronization system for measurement and adjustment. NTP requests coming from the clients will be verified and allowed into the Client Communication subsystem.   



## Specifications and Constraints

DS01 - The device shall allow remote encrypted access through SSH.  
This is to provide secure administrator access with minimal vulnerabilities.  

DS02 - The device shall allow Admin access through SSH key Authentication.  
SSH Key Auth replaces password authentication to limit human error through easily compromised passwords.   

DS03 - The device shall prohibit remote root login.  
This is to prevent attackers from gaining full system control at login.  

DS04 - Traffic on all ports except TCP 4460, 22, and UDP 123 shall be restricted.  
Limiting available ports limits potential access points and vulnerabilities attackers can exploit.  

DS05 - The device shall allow authorized users to monitor NTP service actions and synchronization status.   
Secure monitoring of system operations is imperative for the long term effectivness of a system. 

DS06 - The device shall store server health data, Chrony logs, and security logs in a database for admin monitoring.   
This allows admins to monitor the functionality of the NTP server.  

DS07 - The device shall conform to SSH protocols defined in RFC 4251.  
Compliance with SSH standards ensures compatibility with existing SSH clients and provides a secure method for system access. 

DS08 - The software employed shall be free and open source.  
This is to make the construction of this system accessible and allow maximum customization for any user who may choose to undertake this project. 


## Overview of Proposed Solution

There are two major areas of focus for this subsystem being security and monitoring. Both of which will be discussed here.   

For inbound security, a few softwares will be employed to ensure the safety of the server. NFTables will serve as the system firewall, blocking unused ports and restricting outside access unless from specified sources. Fail2Ban is an intrusion prevention software that will monitor NFTables’s logs and dynamically ban IP addresses that act suspiciously. Together these softwares will ensure traffic is coming from the sources we expect and into the server through the ports we expect.   

For monitoring the systems functions we will have a few systems in place. We will develop a database using SQLite to hold information regarding the function of the server. This will include logs from Chrony, to monitor NTP requests from clients, offset, accuracy of time sources, etc.. Logs from NFTables will be included to monitor potential threats and the flow of traffic. And general system information will be included such as CPU, memory, and disk usage. This information will be collected by a Python script, and inserted to the database using SQL. This script will trigger on set intervals to ensure the information in the database is recent and accurate. An admin will be able to view this information by connecting to the server using Secure Shell (SSH). Then using Secure Copy Protocol (SCP) the admin will download a copy of the database and then display it on their PC as a web app using Streamlit. Further description of this process is included in the Analysis section.   



## Interfaces

**Inputs:**  
| Input                                         | Source                          | Purpose                        |
|-----------------------------------------------|---------------------------------|--------------------------------|
| Inbound NTP requests on UDP port 123          | Clients                         | Requests for Synchronized time |
| Inbound Upstream NTP requests on UDP port 123 | Upstream NTP servers (NIST)     | Additional Reliable Timesource |
| Clock offset, stratum, synchronization status | Clock Synchronization Subsystem | Monitoring                     |
| NTP Server and Client Statistics              | Client Communication Subsystem  | Monitoring                     |
| Inbound SSH Communication on TCP port 22      | Admin PC                        | Admin control and monitoring   |
| Inbound NTS-KE Communication on TCP port 4460 | Clients                         | Authentication                 |


**Outputs:**  
| Output                                                     | Destination          | Purpose                                             |
|------------------------------------------------------------|----------------------|-----------------------------------------------------|
| Outbound SSH Communication on TCP port 22                  | Admin PC             | Monitoring and Control                              |
| Outbound NTS-KE Communication on TCP port 4460             | Clients              | Authentication                                      |
| Outbound NTP requests                                      | Upstream Timesources | Clock Synchronization                               |
| Copied database files using SCP through SSH on TCP port 22 | Admin PC             | Monitoring and Dashboard creation through Streamlit |
| Responses to NTP requests on UDP port 123.                 | Clients              | Transmition of Synchronized time to clients         |



## BOM

As this is a software focused subsystem, all materials listed will be software.
 
| Software  | Function                                                            | Source                                                      | Cost |
|-----------|---------------------------------------------------------------------|-------------------------------------------------------------|------|
| OpenSSH   | Secure remote access and file transfer                              | https://www.openssh.org/                                    | $0   |
| NFTables  | Traffic filtering and firewall                                      | https://wiki.nftables.org/wiki-nftables/index.php/Main_Page | $0   |
| Fail2Ban  | Intrusion Prevention                                                | https://github.com/fail2ban/fail2ban                        | $0   |
| Python3   | Data collection, database initialization, and dashboard programming | https://www.python.org/downloads/                           | $0   |
| SQLite    | Information storage database                                        | https://www.sqlite.org/                                     | $0   |
| Streamlit | Admin monitoring dashbaord                                          | https://streamlit.io/                                       | $0   |

All of the above softwares are free and open source. 


## Analysis

### Security:
Given that our project aims to be a robust and secure time server, it is essential that measures are taken to ensure that no unauthorized or tampered access is given. However, several considerations must be accounted for:
- This device inherently cannot be a closed system, as it relies on external inputs and signals.
- These external inputs may then be part of our threat model.* 
- When covering our threat model, we do not want to interfere with the proper operation of the device as a whole.
- Due to our limited computing power, security measures must maintain a lightweight operational cost.

In keeping with these considerations, two programs will be used in complementary fashion. nftables and Fail2Ban to limit access to inputs in the correct locations.

* Notably, this subsystem is not concerned with the validity of the time sources received, but rather the integrity of the device as a whole. 

**nftables**
nftables is a Linux based packet filtering and classification framework. Through the Linux kernel's Netfilter framework, it allows administrators to control how packets are handled, even before they reach their desired location.  It can filter traffic on both a per-packet an per-flow basis. [Nftables]

The following describes the layout and structure of nftables:
Table: a container that organizes chains, sets, etc.
Chain: An ordered set of filtering rules.
Rule: Determines when particular actions are performed on a packet.
Hook: Determines where a base chain operates.
Set: A collection of data including port numbers, IP address, etc.
Policy: Determines default behavior of a base chain when there is no corresponding rule.
Counter: records bytes and packets that are assigned to a rule.
[Nftables Commands]

Due to the nature of the device, our primary hook will be the "Input" for received signals, while the "Output" will be used also.

Additionally, nftables can perform the following functions:
Connection Tracking: distinguish different forms of traffic, including new, related, established, or invalid traffic.
Rate Limiting: This restricts the rate at which certain packets are received and handled.  Special care must be taken with this functionality so as to not limit legitimate time source reception.
Packet Logging: Log information about packets, allowing admins and Fail2Ban to identify malicious actors.


**Firewall Policy**
//This section will be elaborated on further with a table and exact specifications.

In principle, the firewall will default to denying incoming traffic, while only permitting select traffic, such as SSH, NTS, NTP.  Additionally, established traffic, or traffic that is coming from the client and time sources, will also be permitted. 

Installation and Configuration:
	sudo apt install nftables

**Fail2Ban**
While nftables is primarily acting as a static firewall, acting in a rigid and predetermined capacity in our implementation, Fail2Ban offers a dynamic complement. It monitors system logs and dynamically restricts access to suspicious or malicious IP addresses. [Fail2Ban]

Fail2Ban operates generally in this process:
1) Log Generation and collection
- nftables creates a log of network events, Fail2Ban receives it.
2) Filter Comparison and Response
- When a log matches a filter a certain number of times, a predetermined response is taken, which is often a ban
- This ban is enacted by tracing the log back to the offending IP address, and then dynamically changing the firewall set.
[Fail2Ban Operation]

For our purposes, this will largely remain unchanged.  However, we will include a duration on these dynamic bans, and a strict set of rules so that legitimate sources are not incorrectly flagged.

The following describes several key components of Fail2Ban:
Filter: A set of patters used to identify suspicious actors.
Jail: Connects a filter to a response.
Backend: Determines how log info is gathered
Action: The response to a violation
Ban: the blocking of traffic from offending IP addresses.
[Fail2Ban Configuration]


Installation and Configuration:
	sudo apt install fail2ban
//these are general confifurations, we still need to add the exact rules for various signals and such.
| Parameter | Description | Proposed Value |
|---|---|---|
| `maxretry` | Number of detected violations before banning | 3 |
| `findtime` | Time window in which violations are counted | 600 seconds |
| `bantime` | Duration of the IP restriction | 36,000 seconds |
| `backend` | Method of collecting logs | TBD |
| `banaction` | Mechanism used to restrict traffic | nftables |
| `ignoreself` | Exempt self from ban | true |

Notably, a sophisticated attacker might potentially cause a system slowdown with an attack that forces Fail2Ban to constantly act.  Thus, it's ability to draw on the CPU will be limited via ... (will add more at the recommendation of our advisor)

https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf  

**nftables and Fail2Ban**
Together, these two should offer a robust set of security for this project.

Packets will be received and handled by nftables, they will be logged and potentially blocked if malicious. Those logs will then accessed by Fail2Ban, which covers for nftables' weaknesses.



//It is here that a box diagram will show the cooperation of nftables and Fail2Ban

**Comparison*
| Method | Pros | Cons |
|---|---|---|
| nftables and Fail2Ban | Customizable, dynamic protection, modern infrastructure. | Requires extensive configuration of firewall rules and detection filters. |
| nftables alone | Minimal additional resource consumption. | No automatic log-based ban. |
| iptables and Fail2Ban | Mature and widely documented. | Older firewall interface, no longer updated. [Nftables Comparison] |
--------


### Monitoring:  
For all systems like this administrators need to be able to see what is happening at any given time. However, this needs to be handled in a way that ensures the security of the device and also does not inhibit general functionality.   
	To achieve this, we will make use of SSH (Secure Shell). It is a network protocol that creates an encrypted connection between a client (Administrator PC) and server (NTP Server). The NTP server will run an SSH server, allowing an authenticated client to connect and run commands on the server remotely. This SSH server will allow connections on TCP port 22 and will run completely independently on the NTP Server and its functionality[RFC 4251].   
	To connect to a server machine, the client can run:  
  ```
	ssh admin@192.168.0.1 (example IP)
```
Which will open up a terminal on the server and allow the administrator to run commands that operate on the server's system and not the clients. The results of these commands are securely transmitted back to the client over port 22. A SSH connection happens through 7 main steps[SSH Steps]:    


**1. Connection establishment**  
The client establishes a TCP connection with the server using the 3-way TCP handshake on port 22.   

**2. Version Negotiation**  
The server sends a list of supported versions to the client, and the client selects from that list the version it wants to use for the rest of the communications.   

**3. Algorithm Negotiation**  
There are many algorithms that SSH uses to authenticate communication. Some of their functionalities are: generating session keys, data encryption, digital signature authentication, and data integrity protection. There are multiple algorithms that do each of these things and the client and server agree on which ones to use.   

**4. Key Exchange**  
Using the algorithms decided on in step 3, the server and client device on keys that will be used to establish a channel for encrypted communication. 

**5. User Authentication**  
When wanting to connect, the client sends a request to the server. There are two primary methods of authentication and they are password and key authentication. If password auth is selected, the client gives the server its username and password and the server compares it to a list of verified users and allows or denies the connection accordingly. For key authentication the client sends its username, public key, and public key algorithm to gain access.  

**6. Session Request**  
Once authentication succeeds the client sends a session request to the server, requesting a specific kind of service.  

**7. Session Interaction**  
With the request accepted the server and client exchange secure information over the established connection.  

Default SSH configuration requires a user password that can be forgotten, lost, and compromised. To further ensure the security of this system we will be implementing SSH Key Authentication. This authenticates both the user and the PC they’re using by requiring both a passphrase, and also the secret key that is stored on the administrator PC[SSH Key Auth]. This means that an attacker would require both the admin's password, and the PC used to access it, adding another layer of security. 
	SSH Key Authentication can be setup on a Debian machine with the following process:  

```
PS: The Process of configuring SSH Key Authorization will be included in the final form of Detailed Design. It will be implemented over winter break
```

SSH provides the method for connecting to the server, it however is not what collects the data we will need to monitor the NTP server’s operations. 
To best collect and store the information a few additional systems will be used. A Python script will be used to collect the data from the server using terminal commands and store that information in a database through SQLite.  

Below is the schema for the database that will be implemented with SQLite:

<img src="../figures/capstone_database_schema.svg" alt = "DB Diagram" width="600">

The information that will be inserted into this database will be collected with various commands, whose output the python script will search through to pull what's needed.  

The commands are as follows [Linux Commands][Nftables commands]:  

_chronyc -n tracking:_   
	Provides information on individual NTP requests such as source Ip, offset, reference time, delay, and stratum. It will be used by ntp_metrics and ntp_logs tables.   

_sudo chronyc serverstats:_  
	Displays traffic statistics for the chrony daemon. Shows interactions with clients, and various statistics related to its function as an NTP source for clients.  It will be used by ntp_metrics.  

_chronyc -n sources -v:_  
	Displays information on the various time sources the NTP server has. Their original location, stratum, and priority. Will be used by ntp_sources.   

_chronyc -n sourcestats -v:_  
	Returns a history of NTP samples per source. Shows drift rate and offset estimation. Will be used by ntp_metrics  

_sudo chronyc -n clients_  
	Holds a list of clients and information about them. Will be used by ntp_clients.  

_sudo nft list ruleset:_  
	This command lists rules, and live byte counters for network sources. Will be used by firewall_logs.  

_sudo journalctl -u ssh:_  
	Lists SSH uses on the machine. Contains a list of who remoted into the server and when. Contains NFTables logging as well if configured.  

_cat /proc/stat:_   
	Displays CPU usage in the given moment. To get an idea of CPU percentage usage, it needs to be called twice and the difference calculated. Will be used by system_metrics.  

_free -m:_  
	Displays system memory utilization. Will be used by system_metrics.  

_cat /sys/class/thermal/thermal_zone0/temp:_  
	Displays CPU temperature. Will be used by system_metrics.  

_df -h /:_  
Shows the total, used, and available disk space. Will be used by system_metrics.  

```
PS: The script that will be used to implement and add data to the databse in under development and will be present in the final submission of detailed design.
```

With the database implemented, the admin has access to any information they may need to monitor the function of the server. The tables themselves can be accessed through various SQL queries that will return tables. For example the query:  

```
Select * from ntp_logs
where src_ip = '192.168.0.1'
```

This would return a table that shows every time the computer at  ip 192.168.0.1 communicated with the NTP server.  
	While this method is completely functional and would showcase all the necessary information to an admin familiar with SQL, a more streamlined method will be implemented using Streamlit.  
	Streamlit is the open-source data app framework that turns data into interactive apps and dashboards, written in python[Streamlit]. It would allow the user to see charts and graphs that represent server function without needing to know SQL or interpret rows of numbers. Streamlit will run on the admin’s computer to limit memory usage on the server. The admin can connect to the server using SSH, and retrieve a copy of the entire server database. Streamlit will then turn that information into easy-to-read charts and graphs.  
	To retrieve the database data from the server without risking security SSH protocol SCP will be utilized. SCP stands for Secure Copy Protocol and is a method to securely transfer files between a server and remote client over an SSH connection[SCP]. This will allow us to transfer files without needing to open up additional ports and create more potential vulnerabilities. 
	The process of retrieving database copies from the server is as follows:  
	**Step 1:** Create a copy of the database. SQLite has the built-in command “.backup” that safely copies a live database into a new file.  
	
```
sqlite3 ntp_database.db
.backup 'ntp_database_backup.db' #create a copy of ntp_database.db called ntp_database_backup
```
**Step 2:** Then from the admin’s computer:  
```
scp username@server_ip:/path/to/database/backup /path/to/local/directory/
```
This command will use SCP to transmit the database backup to the admin’s PC. This process can be automated using cron and with an admin PC that maintains a connection.   
**Step 3:** Then using a Streamlit script written in python, that information will be displayed as a web display. 
```
import sqlite3            #used to interact directly with SQLite databases
from pathlib import Path  #allows the use of file paths
import streamlit 

DB_PATH = Path(__file__).parent / "ntp_database_backup.db"

streamlit.set_page_config(
    page_title="NTP Server Monitor",
    layout="wide"
)

streamlit.title("NTP Server Monitoring Dashboard")

# This is a mockup showing a very barebones example. The actual script and dashboard is under development and will be present after winter break. 
```

### Analysis of other Monitoring options:

| Method                      | Pros                                                                                                                                                | Cons                                                                                                                                                                                                                                                                                     |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Streamlit[Streamlit] and SQLite[SQLite]**        | Highly customizable interface and GUI. Allows for Automatic updates. Limited resources required by the server because of how light the software is. | More complicated setup and configuration. Requires knowledge of Python, and SQL. This method also will need to write to disk more frequently, increasing the speed that the disk decays.                                                                                                 |
| **Prometheus[Prometheus] and Grafana[Grafana]**     | Simple and well designed displays and GUIs. Automatically scrapes the server for information for continually updating live displays.                |  This method is heavily resource intensive and risks taking resources from the NTP functionality of the system.                                                                                                     |
| **No GUI software** (Linux Commands Only) | No additional vulnerability, resources used, or softwares added and configured.                                                                     | No visual representation of data, all information has to be gleaned from logs and text files. No automatic updates, the commands have to be manually run every time the admin wants to see the status of the system. Also requires a higher level of system knowledge and understanding. |


### Notes For the Grader: 

Specific steps for configuration and setup of SSH Key Auth, the SQLite database, the data collection for the database, the Streamlit dashbaord, and all scripts related to these things are still under development and will be present in the final form of this document. The operational flowchart will also be implemented in the future. 

Mechanical models, electrical schematics, and PCB layouts are not applicable to this subsystem.  

## References

[Nftables] ArchWiki, “Nftables.” [Online]. Available: https://wiki.archlinux.org/title/nftables

[Nftables Commands] Netfilter Project, “Quick reference—nftables in 10 minutes,” nftables Wiki. [Online]. Available: https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes

[Fail2Ban] Fail2Ban Developers, “Fail2Ban,” GitHub. [Online]. Available: https://github.com/fail2ban/fail2ban

[Fail2Ban Configuration] Fail2Ban Developers, “jail.conf,” GitHub. [Online]. Available: https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf

[Fail2Ban Operation] DigitalOcean, “How Fail2Ban works to protect services on a Linux server.” [Online]. Available: https://www.digitalocean.com/community/tutorials/how-fail2ban-works-to-protect-services-on-a-linux-server

[Fail2Ban Integration] Fail2Ban Developers, “nftables.conf,” GitHub. [Online]. Available: https://github.com/fail2ban/fail2ban/blob/master/config/action.d/nftables.conf

[Nftables Comparison] Netfilter Project, “Main differences with iptables,” nftables Wiki. [Online]. Available: https://wiki.nftables.org/wiki-nftables/index.php/Main_differences_with_iptables

[Chrony]“Chrony – Introduction,” chrony-project.org. https://chrony-project.org/ (accessed Dec. 03, 2026).  

[Nftables]“Nftables - ArchWiki,” wiki.archlinux.org. https://wiki.archlinux.org/title/nftables (accessed Dec. 03, 2026).  

[RFC 4251]“Hjp: Doc: RFC 4251: The Secure Shell (SSH) Protocol Architecture,” www.hjp.at. https://www.hjp.at/doc/rfc/rfc4251.html (accessed Dec. 03, 2026).

[SSH Steps]G. P. Yuanyuan Feng, “What Is SSH? How Does SSH Work? - Huawei,” info.support.huawei.com, July 22, 2021. https://info.support.huawei.com/info-finder/encyclopedia/en/SSH.html (accessed Dec. 03, 2026).   

[Linux Commands]Burr Sutter and Bob Reselman, “Linux Commands Cheat Sheet,” Red Hat Developer, Sept. 06, 2022. https://developers.redhat.com/cheat-sheets/linux-commands-cheat-sheet (accessed Dec. 03, 2026). 

[nftables commands]“Quick Reference-Nftables in 10 Minutes - Nftables Wiki,” wiki.nftables.org. https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes (accessed Dec. 03, 2026).  

[SSH Key Auth]T. Ylonen and C. Lonvick, “The Secure Shell (SSH) Authentication Protocol,” www.rfc-editor.org, Jan. 2006, doi: 10.17487/RFC4252.  

[SQLite]SQLite, “SQLite Documentation,” Sqlite.org, 2019. https://www.sqlite.org/docs.html (accessed Dec. 03, 2026).  

[Streamlit]Streamlit, “Streamlit Docs,” docs.streamlit.io, 2024. https://docs.streamlit.io/ (accessed Dec. 03, 2026).  

[Prometheus]Grafana Labs, “Query Metrics With Prometheus,” Grafana Labs. https://grafana.com/docs/grafana-cloud/ai-tools/mcp-servers/oss-mcp/guides/query-metrics-with-prometheus/ (accessed Dec. 03, 2026).  

[Grafana]Grafana Labs, “Introduction,” Grafana documentation. https://grafana.com/docs/grafana/latest/fundamentals/ (accessed Dec. 03, 2026).  

[SCP]“Scp(1) - Linux Manual Page,” Man7.org, 2025. https://man7.org/linux/man-pages/man1/scp.1.html (accessed Dec. 03, 2026).  

