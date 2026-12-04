# Client Communication


## Function of the Subsystem

The client communication subsystem is responsible for the security and delivery of the Network Time Protocol (NTP) data to the different devices on the network. It interfaces directly with the Clock Synchronization system to relay the system time dictated by that system to its clients. Chrony is the software driving all NTP communication and synchronization. It allows the communications to be secured by Network Time Security (NTS) protocol. 

Upon startup the subsystem will receive the system time, as dictated by the Clock Synchronization subsystem. Before any NTP data will be transferred all clients must be authorized. To do this NTS uses the TLS handshake. This handshake takes place by the client initially reaching out to the server to ask for permission to communicate. Once accepted the client and server will negotiate credentials to be used during future communications. Once established, the server will give the client cookies that allow the server to recover cryptographic materials, the handshake concludes, and does not need to be repeated as long as the client possesses usable cookies. 

Now that the client is an authorized NTP recipient, it can request data from the server. The client constructs a request containing four main sections. A unique identifier, one of the NTS cookies, the number of cookies it would like in return, and an authenticator. This completed packet is then sent to the server. 

The server will validate the request using the cookie and construct an NTP response. It will capture its system time at the moment it receives the request. It will construct its response including the 3 timestamps it possesses, its estimated offset, and its return cookies before sending it back to the client. 

The client will validate the response and then calculate its estimatded offset from the server clock using the four timestamps it possesses. It will then correct its system clock by slewing to the desired time. 


## Specifications and Constraints

CC01 - The subsystem shall authenticate all necessary Server-to-Client transmissions.     
This is to satisfy the project requirement of having an NTS authenticated NTP server.   

CC02 - The subsystem shall use UDP port 123 and TCP port 4460 by default.  
These are the default ports for NTP and NTS operations. 

CC03 - Network communication shall be subject to the Device Security Subsystem's firewall configuration.  
This is to ensure only desired communications are allowed into the subsystem. 

CC04 - NTP communication shall operate over any IPv4 compatible interface, without requiring a particular medium.   
IPv4 is supported by a large portion of network-capable devices, and its use will allow for the highest likelyhood of compatibility with clients.

CC05 - The subsystem shall conform to TLS 1.3 protocols defined in RFC 9846.   
This is because TLS 1.3 is a requirement for NTS functionality. 

CC06 - The subsystem shall conform to NTPv4 protocols defined in RFC 5905.   
Conformity to NTP protocols is a requirement for the project.

CC07 - The subsystem shall conform to NTS protocols defined in RFC 8915.  
Conformity to NTS protocols is a requirement for the project.

CC08 - The software employed shall be free and open source.  
This is to make the construction of this system accessible and allow maximum customization for any user who may choose to undertake this project. 

## Overview of Proposed Solution

CC01 will be satisfied through the use of NTS for NTP transmission. NTS (Network Time Security) is a protocol designed to add security functionality to NTP (Network Time Protocol) operations. NTS uses authentication and encryption throughout its communications to ensure transmissions are accurate and from the expected source.   

CC02 will be satisfied by the NTS-specific configuration of the Chrony software[1], and enforced by the use of a firewall to restrict traffic on other ports.   

CC03 will be satisfied by the use of NFTables, a lightweight firewall, to inspect inbound and outbound traffic[2].  

CC04 will be satisfied by conforming to IPv4 standards. This will allow NTP server to communicate over various communication media, such as Ethernet, Fiber Optic Cable, and even WiFi. However, we will only be using ethernet in this design.   

CC05, CC06, CC07, and CC08 will be satisfied by the use of Chrony, and its configurations.   

## Interface with Other Subsystems

This subsystem interfaces directly with the Clock Synchronization (CS) subsystem. CS determines the system time using the GPS and various time sources that is then transmitted to clients through this Client Communication (CC) subsystem. Additionally CC interfaces with the Device Security subsystem through its firewall. Device Security employs NFTables, a secure firewall, to lock down unnecessary ports. CC uses ports 4460 and 123 both inbound and outbound, and as such, NFTables will not restrict traffic on these ports.  

**Inputs**:  
| Input                    | Source                          | Purpose                                                |
|--------------------------|---------------------------------|--------------------------------------------------------|
| Synchronized System Time | Clock Synchronization Subsystem | To be transmitted to clients using NTPv4 transmissions |


**Outputs**:  
| Output               | Destination               | Purpose                                                                       |
|----------------------|---------------------------|-------------------------------------------------------------------------------|
| NTP logs and metrics | Device Security Subsystem | Monitoring                                                                    |
| NTPv4 Transmissions  | Device Security Subsystem | Transmissions to be sent to clients, but first must pass through the firewall |


## BOM

| Software  | Function                                                            | Source                                                      | Cost |
|-----------|---------------------------------------------------------------------|-------------------------------------------------------------|------|
| Chrony    | Handle NTS authenticated NTP communications.                        | (https://chrony-project.org/)                               | $0   |

The only software this subsystem requires in Chrony. 

## Analysis

**NTS and TLS Security**  
A large portion of this project is its Network Time Security (NTS) capabilities. NTS is the protocol that allows the clients of our server to be sure the NTP signal they are receiving is both accurate, and from the device it should be. The additional security of NTS is broken down into two major parts: the TLS handshake, also called NTS-KE, and NTS for NTP [3]. 
	The first portion of this process is the Transport Layer Security (TLS) handshake. It’s the protocol that establishes an initial connection between a server and client and sets the ground rules for their interaction in future communications. The version of TLS selected for this implementation is TLS 1.3. The process is as follows [4]: 


### NTS-KE:
**Step 1**: The client connects to the server via, commonly via TCP, and initiates first contact. TCP is a transfer protocol that prioritizes accuracy of transmitted data over speed, and is the counterpart to UDP. The TCP three way handshake occurs with the client sending a SYN, the server responding with a SYN-ACK to acknowledge the signal, and the client finally responding with an ACK to acknowledge its acknowledgement. At this point the server and client have established a connection but the connection is not yet secured by TLS. [4]  

**Step 2**: The client will begin TLS by sending the server a ClientHello message. This message contains multiple fields that communicate information to the server. The breakdown is as follows:  

       ProtocolVersion legacy_version = 0x0303;    /* TLS v1.2 */
       Random random;
       opaque legacy_session_id<0..32>;
       CipherSuite cipher_suites<2..2^16-2>;
       opaque legacy_compression_methods<1..2^8-1>;
       Extension extensions<7..2^16-1>;

*ProtocolVersion* is hardcoded to 0x0303 as it was a field used in older versions of TLS. In TLS 1.3 the protocol version is actually specified in the Extensions field, however for backwards compatibility the hardcoded 0x0303 is left untouched. 

*Random* is a randomly generated value of 32 bytes. It is used to generate the keying information that will be used to verify the client and server in future communications. 

*Legacy_session* is a 32 byte value that is used when a system is being upgraded to TLS 1.3 from an earlier version.  It allows for backwards compatibility.

*Cipher_suites* is a  list of the symmetric cipher options supported by the client, specifically the record protection algorithm (including secret key length) and a hash to be used with HKDF, in descending order of client preference.

*Legacy_compression_methods* is another field that was used in older versions of TLS where compression was used. In TLS 1.3 this field is a single byte, set to 0.

*Extensions* is the field where most of the client's information is stored. This field includes many subfields that are recommended but not required. The mandatory fields are bolded below. 


       Extension                   TLS 1.3
    supported_groups         [RFC7919] [RFC9846]  
    signature_algorithms     [RFC9846]  
    supported_versions       [RFC9846]  
    psk_key_exchange_modes   [RFC9846]  
    key_share                [RFC9846]  


The client also generates a secret key, and a public key. The public key is included in the ClientHello. 

After all of this information is sent the server knows what the client supports and knows its public key.  [4]  

**Step 3**: ServerHello is the response the server sends after receiving the ClientHello. It is structurally the same as the ClientHello, including the same primary fields. It ,however, only responds with the extensions needed to secure a connection. The ClientHello sends the server its preferred settings and parameters as a list of options and the server selects among those options. Like the client the server also develops both a secret and a public key. The public key is among the extensions returned to the client. At the end of this step the client and server have exchnaged public keys and derived a shared secret.  [4]

**Step 4**: To generate the keys needed to authenticate, TLS uses the HMAC-based Extract-and-Expand Key Derivation Function (HKDF). The function is defined below: 

    HKDF-Expand-Label(Secret, Label, Context, Length) =
             HKDF-Expand(Secret, HkdfLabel, Length)
    
    
    struct {
            uint16 length = Length;
            opaque label<7..255> = "tls13 " + Label;
            opaque context<0..255> = Context;
        } HkdfLabel;

    Derive-Secret(Secret, Label, Messages) =
         HKDF-Expand-Label(Secret, Label,
                           Transcript-Hash(Messages), Hash.length)


With the keys acquired, the server and client encrypt the remaining steps in the handshake with these parameters. This encryption protects the confidentiality of the rest of the authentication.  [4]

**Step 5**: This step is where the server sends its Certificate message. This is done to provide the client with the server’s identity credentials. The client then performs several checks before accepting the server’s identity. The client verifies the server’s, hostname, key usage, and cryptographic validity among others.  [4]

**Step 6**: The server sends a CertificateVerify message to prove that it controls the private key associated with the present certificate. It does this by generating a digital signature using the private key and algorithms, which the server and client agree on via the ClientHello and ServerHello. If the verification from steps 5 and 6 complete, the client has evidence the server possesses the private key and signed the current handshake. [4]

**Step 7**: The server sends a Finished message to the client telling it it possesses the needed secrets and is ready for secure communication.  [4]

**Step 8**: The client responds with its own Finished message to communicate the same thing. With this the TLS handshake is concluded and the devices are able to communicate securely.  [4]

**Step 9**: With the handshake completed, the server and client exchange secret application data. The client sends a NTS-KE request. The server processes it and responds with the negotiated parameters and the initial cookies for NTS communications. The purpose of this step is to allow the different devices to communicate with the various applications running on the respective machines. Examples of such applications are: Web Browsing (HTTPS), APIs and Mobile Apps, Email, Messaging, and Database connections. Of course, for the NTP server, none of these applications will be used.  [4]

This communication took place over TCP port 4460, however once the NTS-KE is complete, that connection ends and the NTP communications happen over UDP port 123. This is because the TCP and the TLS tunnel add much overhead that slows down the rate the devices can communicate. UDP requires much less overhead as it avoids retransmission and ordered-delivery behavior that can introduce variability in timing. [3][5]  

The process is displayed in the diagram below: 

<img src="../figures/TLS_Session_Diagram.svg" alt = "TLS Diagram" width="800">


### NTS for NTP:


**Step 1**: The client creates a standard NTPv4 packet with the NTS extension fields determined in the NTS-KE section appended onto it. The structure of the packet is defined below.  

| ~~ NTPv4 Packet Structure ~~      |
|------------------------------|
| NTPv4 Header                 |
|Unique Identifier             | 
| NTS Cookie                   |
| Cookie Placeholders          |
| NTS Authenticator            | 


The NTPv4 Header contains the bulk of the NTP info and will be further discussed later. The *Unique Identifier* is a random value of at least 32 bytes. This random value is how each request is differentiated from others. The *NTS Cookie* was received in the NTS-KE section and is used to tell the server how to interpret the authentication tags, it does not act as the authenticator itself. The cookie is consumed after use. The *NTS cookie placeholder* is where the client can tell the server how many cookies it wants in return to then use in future communications. The *NTS authenticator* is the information that confirms to the server that the client is an authorized recipient. [3]

**Step 2**: This is when the client authenticates the NTP request. It uses Authenticated Encryption with Associated Data (AEAD) to protect the packet. The formula is described below: [3]

```math
C = \mathrm{AEAD\_Encrypt}(K, N, P, A)
```

$K$ = The Client-to-Server Key.   
$N$ = The Nonce Required by the algorithm. It means "number-used-once" and is used to distinguish individual uses of the function.  
$P$ = The only Value that gets encrypted. All other fields are authenticated, but not encrypted. This field can be left empty.  
$A$ = The NTP Header and Extension Fields.  
$C$ = The Authenticated Encryption Output.  

**Step 3**: The client transmits the packet over UDP port 123. The reason UDP is used over TCP was specified above. [5]

**Step 4**: The server receives the NTP request. This is the most important stage in the Client Communication Subsystem and happens in 4 stages: 
		*4.1* - The server captures the time T2 that the packet arrived at its network interface. It captures this time before doing any analysis on the received packet.  
		*4.2* - The server parses the NTP packet and verifies that it possesses all the required fields that satisfy both NTP and NTS protocols. If the packet is malformed it will reject it.  
		*4.3* - Recover NTS credentials. The server will extract the cookie from the request, retrieve all necessary keys from it. This allows the server to know how to respond with the client without it needing to have a record of all past interactions.  
		*4.4* - Verify the NTS authenticator. With the Client-to-Server (C2S) key and AEAD algorithm extracted from the cookie the server will verify the NTS authenticator sent with the request. If it succeeds, the packet will be accepted as an NTP request.[3]  

**Step 5**: The server will construct an NTP response. The server will use the current synchronized time provided by the Clock Synchronization Subsystem. Four total timestamps are needed to perform the synchronization. 

$T_1$ = The time the client originally sent the request  
$T_2$ = The time the server initially received said request  
$T_3$ = The time the server sends its response  
$T_4$ = the time the client receives the response from the server  


It creates an NTP response containing[6]:  


| Bits | Field Name | Description (in an S2C Packet) |
| :--- | :--- | :--- |
| 0–1 | **LI** (Leap Indicator) | Warns of a coming leap second (A +1s or -1s skip in system time). |
| 2–4 | **VN** (Version Number) | NTP protocol version (typically 4 for NTPv4) |
| 5–7 | **Mode** | Association mode. Set to "Server" for an S2C response. |
| 8–15 | **Stratum** | Distance from the reference clock (1 = primary reference, 2–15 = secondary) |
| 16–23 | **Poll** | Signed integer representing the max interval between messages in $log_2$ seconds. |
| 24–31 | **Precision** | Signed integer representing the precision of the server's system clck in $log_2$ seconds. |
| 32–63 | **Root Delay** | 32-bit signed fixed-point number indicating total round-trip delay to the primary reference clock (in seconds). |
| 64–95 | **Root Dispersion** | 32-bit unsigned fixed-point number indicating max error relative to the primary reference clock (in seconds). |
| 96–127 | **Reference ID** | Identifies the server's clock source). |
| 128–191 | **Reference Timestamp** | 64-bit timestamp of when the server's system clock was last set or corrected. |
| 192–255 | **Origin Timestamp** $(T_1)$ | 64-bit timestamp copied directly from the client's **Transmit Timestamp** ($T_1$) when the request was sent. |
| 256–319 | **Receive Timestamp** $(T_2)$ | 64-bit timestamp of when the client's request arrived at the server. |
| 320–383 | **Transmit Timestamp** $(T_3)$ | 64-bit timestamp of when this S2C reply departed the server. |


$T_3$ is a challenge due to the fact that a lot of cryptographic processing happens after it is captured. To best counter this, $T_3$ needs to be captured as one of the last things added to the packet to have the least possible amount of steps after it, before transmission. [5]

**Step 6**: The server generates replacement cookies according to the amount specified in the clients original request. [3]

**Step 7**: The server authenticates and transmits its response. It follows the same AEAD algorithm agreed upon previously, and formats the packet in the same structure as step 2. However, instead of the C2S key, it uses the Server-to-Client (S2C) key instead. Once the packet has been authenticated it transmits it over UDP port 123. [3]

**Step 8**: The client receives the response and immediately captures $T_4$. It then follows the same verification process as step 4, this time retrieving and storing the returned cookies for future use. Once the packet has been accepted, it uses the 4 timestamps to calculate the clock offset and trip delay. 

It will then calculate the offset ($\theta$) and the round trip delay ($\delta$) with the following formulas


Offset:  

$$
\boxed{\theta = \frac{(T_2 - T_1) + (T_3 - T_4)}{2}}
$$

Round Trip Delay:  

$$
\boxed{\delta = (T_4 - T_1) - (T_3 - T_2)}
$$

With the calculations complete and the timestamps acquired, the client is able to update its local clock according to any processes and algorithms it chooses. [3]



This process continues repeatedly every time the client wants its clock updated.  


The below diagram showcases this process: 

<img src="../figures/NTP_Request.svg" alt = "NTP Diagram" width="600">


### Notes For the Grader: 

Specific steps for configuring Chrony to operate in the ways specified previously are not yet included in this document. Setup and config steps are coming, and will be implemented by the start of Captsone II. Due to the nature of this subsystem, in lieu of an operational flowchart that showcases decision making, I went with two sequence diagrams that show the processes involved. I considered this fitting because the vast majority of this subsystem is the following of sequences, however if you'd perfer that I include something other than them, let me know and I will. 

Mechanical models, electrical schematics, and PCB layouts are not applicable to this subsystem.


## References

[1]“Chrony – Introduction,” chrony-project.org. https://chrony-project.org/ (accessed Dec. 03, 2026).  

[2]“Nftables - ArchWiki,” wiki.archlinux.org. https://wiki.archlinux.org/title/nftables (accessed Dec. 03, 2026).  

[3]D. Franke, D. Sibold, K. Teichel, M. Dansarie, and R. Sundblad, “Network Time Security for the Network Time Protocol,” Sept. 2020, doi: 10.17487/rfc8915.  

[4]E. Rescorla, “The Transport Layer Security (TLS) Protocol Version 1.3,” July 2026, doi: 10.17487/rfc9846.   

[5]D. Mills, J. Burbank, and W. Kasch, “Network Time Protocol Version 4: Protocol and Algorithms Specification,” June 2010, doi: 10.17487/rfc5905.

[6]D. L. Mills, “NTP Procedure Descriptions and Flow Diagrams.” University of Delaware, Apr. 16, 2005. Accessed: Dec. 03, 2026. [Online]. Available: https://www.ntp.org/reflib/brief/flow/flow.pdf  

