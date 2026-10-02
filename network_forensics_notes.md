# Network Forensics: Packet Capture, TCP Analysis and DNS Investigation

## Introduction

In my study of Digital Device Forensics, I have been learning Network Forensics and how network traffic can be examined as digital evidence.

My main focus has been understanding how network communication is represented in packet captures, how Wireshark can be used to analyse that traffic, and how I can reconstruct events from the evidence instead of making assumptions.

The main forensic principle I have learned is:

> **Observation is not the same as interpretation, and interpretation is not the same as conclusion.**

I should only conclude what the available evidence supports. If the evidence is insufficient, I should identify what remains unknown and determine what additional evidence is needed.

---

## 1. What Network Forensics Means to Me

I understand network forensics as the systematic examination of network-related evidence in order to determine what happened during a suspected event or incident.

Network communication produces evidence that can help me investigate questions such as:

- Which devices communicated?
- When did communication occur?
- Which IP addresses were involved?
- Which ports were used?
- Which protocols were involved?
- Which domains were queried?
- What services were accessed?
- Was a TCP connection established?
- What data was exchanged?
- Did the traffic show signs of compromise?
- What other evidence can corroborate the network activity?

Network forensics is not simply about finding a suspicious packet. I have learned that I need to reconstruct events from multiple pieces of evidence and reach conclusions that are supported by those observations.

---

## 2. Sources of Network Forensic Evidence

The evidence available to a network forensic investigator can come from several sources.

Some important sources include:

- Packet captures such as PCAP and PCAPNG files
- Firewall logs
- IDS logs
- IPS logs
- DNS logs
- Proxy logs
- Authentication logs
- VPN logs
- DHCP logs
- Router and network-device logs
- Wireless logs
- Network flow records

A packet capture can provide detailed information about individual network communications, while a firewall log may provide information such as source, destination, port, protocol, time, and whether traffic was allowed or blocked.

I have learned that these sources can be correlated to reconstruct a more complete timeline.

---

# 3. Understanding Network Communication

Before analysing network traffic, I need to understand what is actually being communicated.

## Data

Data is the information being transmitted between systems.

## Protocol

A protocol is a defined set of rules that allows systems to communicate and interpret the information being exchanged.

## IP Address

An IP address provides logical addressing at the network layer.

It helps identify the source and destination of network communication.

## MAC Address

A MAC address is associated with a network interface and operates at the data-link layer.

I learned that MAC addresses are primarily relevant to communication on the local network segment. They do not normally identify the final destination across the entire Internet.

## Port

A port is a logical communication endpoint associated with TCP or UDP.

Common examples include:

- TCP 443, commonly associated with HTTPS
- TCP 22, commonly associated with SSH
- UDP 53, commonly associated with DNS

I should not treat a port number as proof of the application protocol. A service can operate on a non-standard port, and traffic on a conventional port is not automatically legitimate.

---

# 4. Frames, Packets and Segments

I learned that network data is encapsulated as it moves through different protocol layers.

A simplified representation is:

**Ethernet frame → IP packet → TCP segment → application data**

A frame operates at the data-link layer.

An IP packet operates at the network layer.

A TCP segment operates at the transport layer.

The application data contains the information being exchanged by the application.

Understanding this structure is important when using Wireshark because Wireshark allows me to examine these protocol layers individually.

---

# 5. TCP and UDP

## TCP

TCP stands for Transmission Control Protocol.

I understand TCP as a connection-oriented transport protocol that provides a reliable and ordered byte-stream service.

TCP uses mechanisms such as:

- Sequence numbers
- Acknowledgements
- Retransmission
- Connection state
- TCP flags

These mechanisms are important during network forensic analysis because they allow me to determine whether a connection was attempted, established, reset, closed, or involved retransmissions and other behaviours.

## UDP

UDP stands for User Datagram Protocol.

UDP is connectionless and does not provide TCP's built-in mechanisms for reliable delivery, ordering, and retransmission.

UDP is not automatically suspicious. It is widely used for legitimate services, including DNS and many other applications.

---

# 6. TCP Three-Way Handshake

One of the most important TCP concepts I learned is the three-way handshake.

The basic sequence is:

**SYN → SYN-ACK → ACK**

### SYN

The client sends a SYN to initiate the TCP connection and synchronize sequence information.

### SYN-ACK

The server responds with a SYN-ACK. It acknowledges the client's SYN and provides its own sequence information.

### ACK

The client sends an ACK acknowledging the server's SYN.

After this exchange, the TCP connection is established.

This distinction is important during forensic analysis.

If I see only:

**SYN**

I can establish that a TCP connection attempt was initiated.

If I see:

**SYN → SYN-ACK → ACK**

I can establish that the TCP connection was successfully established.

A missing SYN-ACK does not automatically prove malicious activity. There can be several legitimate explanations, including filtering, routing problems, server availability issues, and packet loss.

---

# 7. The TCP Five-Tuple

I learned that a network flow can be described using five important values:

1. Source IP address
2. Source port
3. Destination IP address
4. Destination port
5. Transport protocol

For example:

**192.168.10.25:49152 → 203.0.113.50:443 TCP**

This tells me the source, destination, ports, and transport protocol involved in the communication.

The five-tuple is useful when I need to distinguish one network communication from another.

---

# 8. TCP Streams and Session Reconstruction

Individual packets often represent only pieces of a communication.

A TCP stream represents the ordered TCP data associated with a particular TCP connection.

Wireshark provides the ability to follow a TCP stream so that I can examine the communication in a more reconstructed form.

This is useful when I want to understand what happened during a particular TCP connection instead of examining isolated packets.

I also learned that a TCP connection is not necessarily the same thing as an entire application session. An application session can involve several communications, such as DNS resolution followed by TCP and TLS communication.

If the traffic uses TLS, following the TCP stream does not automatically decrypt the application data. I may still be able to observe metadata and TLS-related information, while the actual application content remains encrypted unless appropriate keying material is available.

---

# 9. Packet Capture and PCAP

Packet capture means recording network traffic that is visible from a particular capture point or network interface.

PCAP and PCAPNG are common formats used to store captured network traffic.

The location of the capture is extremely important.

If I capture traffic on my own workstation, I should not assume that I will automatically see communications occurring between other computers.

The traffic that I can observe depends on where I capture it and what the network makes visible to that capture point.

## Promiscuous Mode

Promiscuous mode can allow a network interface to accept frames that are not specifically addressed to that interface, but this does not mean that the interface will magically receive all network traffic.

The network infrastructure still determines what traffic actually reaches the interface.

---

# 10. Wireshark's Main Areas

When analysing a capture in Wireshark, I can generally work with three main areas:

### Packet List

The Packet List displays individual packets and provides summary information such as:

- Packet number
- Time
- Source
- Destination
- Protocol
- Length
- Information

### Packet Details

The Packet Details section shows Wireshark's decoded interpretation of the selected packet.

I can expand protocol layers such as:

- Frame
- Ethernet
- IP
- TCP or UDP
- Application-layer protocols

### Packet Bytes

The Packet Bytes section shows the raw bytes of the selected packet in hexadecimal and ASCII representation.

This gives me a progression from a high-level packet summary to detailed protocol interpretation and finally to the underlying raw data.

---

# 11. Capture Filters and Display Filters

I learned an important distinction between capture filters and display filters.

## Capture Filter

A capture filter is applied during live packet capture.

It determines which traffic is collected and stored.

This means that a restrictive capture filter can cause important evidence to be absent from the resulting capture.

For forensic collection, this can be dangerous because traffic that was never captured may not be recoverable later.

## Display Filter

A display filter is applied to traffic that has already been captured.

It determines which packets are currently displayed to me.

The underlying packets can still exist in the capture file even when they are hidden by a display filter.

This makes display filters particularly useful during forensic analysis because I can narrow a large capture without removing the original evidence.

---

# 12. Why I Should Start With an Investigative Question

I learned that I should not simply open a large PCAP and randomly click through thousands of packets.

Instead, I should start with an investigative question.

For example:

- Did this computer communicate with a particular IP?
- What DNS queries did this computer make?
- Did this computer establish TCP connections with external systems?
- What happened inside a particular TCP connection?
- What happened immediately before and after a suspicious communication?

The question determines the evidence I need to examine and helps me choose appropriate filters.

For example, if I am investigating one workstation in a capture containing traffic from many computers, I can use the workstation's IP address to narrow my analysis.

This saves time and gives me a focused view of the evidence.

---

# 13. DNS Fundamentals

DNS stands for Domain Name System.

DNS solves the problem of translating human-readable domain names into information that systems can use to locate services, commonly IP addresses.

A simplified process is:

**Client → Recursive DNS Resolver → DNS infrastructure → Resolver → Client**

A client may ask a recursive DNS resolver for information about a domain.

If the resolver already has a valid answer in its cache, it may return the cached answer.

Otherwise, the resolver may perform additional DNS resolution.

This is why DNS caching can make repeated lookups faster.

---

# 14. Recursive and Authoritative DNS Servers

I learned that recursive and authoritative DNS servers have different roles.

A **recursive DNS resolver** receives DNS requests from clients and performs the resolution process on their behalf.

An **authoritative DNS server** holds authoritative DNS information for a domain.

A simplified resolution process can therefore involve:

**Client → Recursive Resolver → Authoritative DNS Server → Recursive Resolver → Client**

However, caching can change this process because the recursive resolver may already have the required information.

---

# 15. DNS Queries and DNS Responses

I use a simple mental model:

**DNS query = question**

**DNS response = answer**

For example, a workstation may ask:

"What IPv4 address is associated with updates.company.com?"

The DNS server may respond with:

**updates.company.com → 203.0.113.50**

The query tells me what DNS information the client requested.

The response tells me what DNS information was returned.

If I only see the query, I cannot automatically determine what answer was returned.

If I see both the query and the response, I can examine the returned DNS information.

---

# 16. DNS Record Types

Some important DNS record types I have learned are:

### A Record

An A record associates a hostname with an IPv4 address.

### AAAA Record

An AAAA record associates a hostname with an IPv6 address.

### CNAME Record

A CNAME record indicates that one domain name is an alias for another domain name.

### MX Record

An MX record identifies mail servers associated with a domain.

### NS Record

An NS record identifies authoritative name servers for a domain.

### TXT Record

A TXT record contains text information associated with a domain and can have several legitimate uses.

For network forensics, A and AAAA records are especially important because they can provide IP addresses that I can investigate in the rest of the capture.

---

# 17. DNS as a Forensic Investigation Starting Point

DNS can provide an important starting point for investigating network activity.

Suppose I discover:

**192.168.10.25 → DNS server**

Query:

**suspicious-domain.example**

From the query alone, I can establish that the workstation queried that domain.

I cannot automatically establish that:

- the domain is malicious,
- the computer connected to the domain,
- the DNS query succeeded,
- the computer received a particular IP,
- data was exchanged,
- the computer was compromised.

If I also see a DNS response:

**suspicious-domain.example → 203.0.113.50**

I can establish that the DNS response associated the domain with that IP address at that point in the observed DNS exchange.

I can then investigate whether the workstation communicated with 203.0.113.50.

---

# 18. DNS to TCP Investigation Chain

One of the most useful investigation patterns I have learned is:

**DNS query → DNS response → resolved IP → connection attempt → TCP handshake → application communication**

For example:

### Step 1: DNS Query

192.168.10.25 asks its DNS server for:

**updates.example.com**

### Step 2: DNS Response

The response gives:

**updates.example.com → 198.51.100.20**

### Step 3: TCP SYN

The workstation sends:

**192.168.10.25 → 198.51.100.20 TCP SYN**

This establishes that a TCP connection attempt was initiated.

### Step 4: TCP SYN-ACK

The destination responds with:

**198.51.100.20 → 192.168.10.25 TCP SYN-ACK**

### Step 5: TCP ACK

The workstation sends:

**192.168.10.25 → 198.51.100.20 TCP ACK**

Now I can conclude that a TCP connection was successfully established.

This gives me a much stronger forensic sequence than looking at the DNS query alone.

---

# 19. What I Can and Cannot Conclude

This is one of the most important lessons I have learned.

Suppose I observe:

**DNS query**

Then:

**DNS response**

Then:

**TCP SYN**

Then:

**SYN-ACK**

Then:

**ACK**

I can establish:

- The workstation queried the domain.
- The DNS response associated the domain with an IP address.
- The workstation initiated a TCP connection attempt to that IP.
- The TCP three-way handshake completed.
- A TCP connection was successfully established.

However, I cannot automatically conclude:

- The destination was malicious.
- The workstation was compromised.
- Malware was downloaded.
- Data was exfiltrated.
- Credentials were exchanged.
- The traffic was HTTPS.
- The communication was legitimate.
- A particular application was used.

Those conclusions require additional evidence.

---

# 20. Port Numbers Are Evidence, Not Proof

If I see:

**192.168.10.25:49152 → 203.0.113.50:443 TCP**

I know the destination port is 443.

Port 443 is conventionally associated with HTTPS, but the port number alone does not prove that the application protocol is HTTPS.

Likewise, HTTPS traffic is not automatically legitimate.

Malicious software can use encrypted communication.

Therefore, I need to inspect additional evidence such as:

- TLS information
- application-layer protocol indicators
- DNS activity
- destination IP
- timing
- communication frequency
- packet sizes
- firewall logs
- IDS or IPS alerts
- endpoint evidence

---

# 21. Suspicious Domain Does Not Automatically Mean Compromise

I should not make the conclusion:

**Suspicious domain = compromised computer**

simply because I observe an unusual domain.

The domain could belong to:

- legitimate software
- antivirus or security software
- software-update infrastructure
- advertising or tracking infrastructure
- a corporate application
- a CDN
- another legitimate service

Even if the workstation connects to the domain, I still need context.

I should investigate:

- Which host made the query?
- When was the query made?
- What DNS answer was returned?
- Did the host connect to the returned IP?
- Which port was used?
- What application-layer protocol was involved?
- How frequently did communication occur?
- What happened during the connection?
- Is there supporting evidence from other sources?

Only after examining sufficient evidence should I make a forensic conclusion.

---

# 22. A Practical Forensic Mindset

The approach I am developing is:

**Ask a question → identify relevant evidence → analyse the evidence → correlate evidence → identify what is established → identify what remains unknown → collect or examine additional evidence → reach a supported conclusion**

For example:

**Question:** Did the workstation communicate with an external destination after querying a particular domain?

**Evidence:** DNS query

**Next evidence:** DNS response

**Next evidence:** returned IP

**Next evidence:** TCP connection

**Next evidence:** application-layer communication

**Corroborating evidence:** firewall, IDS/IPS, endpoint, authentication, or other logs

This approach is more reliable than deciding what happened based on one unusual packet.

---

# 23. What I Need to Learn Next

The next stage of my Network Forensics study is to move from these foundations into practical Wireshark investigation.

I need to learn how to:

1. Identify DNS traffic in Wireshark.
2. Distinguish DNS queries from responses.
3. Read DNS packet details.
4. Identify A and AAAA responses.
5. Follow a resolved IP into subsequent network traffic.
6. Build a forensic timeline from DNS and TCP evidence.
7. Analyse suspicious DNS behaviour.
8. Correlate DNS evidence with firewall and other logs.
9. Reconstruct application sessions using Wireshark.
10. Identify network traffic patterns that may indicate compromise.

My main objective is not simply to identify "suspicious traffic."

I want to be able to explain **what happened, what evidence proves it, what remains uncertain, and what additional evidence would be required to support a stronger conclusion.**

---

## Key Takeaways

The most important concepts I have learned so far are:

- Network traffic can provide valuable digital forensic evidence.
- Packet captures preserve detailed network activity.
- Capture location determines what traffic can be observed.
- TCP uses a three-way handshake to establish a connection.
- A SYN alone indicates a connection attempt, not a successful connection.
- SYN → SYN-ACK → ACK indicates a completed TCP handshake.
- TCP streams allow me to examine communication as an ordered conversation.
- Capture filters affect what is collected.
- Display filters affect what is displayed from an existing capture.
- Restrictive capture filters can result in permanent loss of potentially important evidence.
- DNS translates domain names into information used to locate services.
- DNS queries are requests for information.
- DNS responses provide the requested information.
- An A record provides IPv4 information.
- A DNS query does not prove that a connection to the destination occurred.
- A DNS response can provide an IP that I can investigate in the rest of the PCAP.
- A completed TCP handshake proves that a TCP connection was established, but it does not prove that the communication was malicious.
- A port number is a clue, not proof of the application protocol.
- A suspicious domain is an investigative lead, not automatic proof of compromise.
- Strong forensic conclusions require sufficient and corroborating evidence.

---

## Conclusion

Studying network forensics has helped me understand that network traffic should be treated as evidence that needs to be interpreted carefully.

I have learned to move from individual observations toward a reconstructed sequence of events.

Instead of simply saying that a computer "visited a suspicious website," I should be able to explain what the packet capture actually shows:

**The workstation queried a domain, received a DNS response, obtained an IP address, initiated a TCP connection, completed the TCP handshake, and then potentially exchanged application data.**

Each statement must be supported by the corresponding evidence.

This evidence-based approach is the foundation I will use as I continue into practical Wireshark analysis, firewall and log correlation, session reconstruction, and analysis of network traffic for signs of compromise.
