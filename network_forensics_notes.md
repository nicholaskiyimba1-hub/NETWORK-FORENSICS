# Network Forensics: Packet Capture, TCP Analysis and DNS Investigation

## Introduction

In my study of Digital Device Forensics, I have been learning how network traffic can be examined as digital evidence. My focus has been understanding how communication is represented in packet captures, how Wireshark can be used to analyse that traffic, and how events can be reconstructed from evidence rather than assumptions.

The main forensic principle I have learned is:

> **Observation is not the same as interpretation, and interpretation is not the same as conclusion.**

A conclusion should be limited to what the available evidence supports. When evidence is insufficient, I should identify what remains unknown and determine what additional evidence would be needed.

## 1. What Network Forensics Means to Me

I understand network forensics as the systematic examination of network-related evidence to help determine what happened during a suspected event or incident. Network evidence can help establish which devices communicated, when communication occurred, which IP addresses and ports were involved, which protocols were observed, which domains were queried, whether a TCP connection was established, and what data may have been exchanged.

Network forensics is not simply about finding an unusual packet. It involves reconstructing events from multiple pieces of evidence and reaching conclusions supported by those observations.

## 2. Sources of Network Forensic Evidence

Network forensic evidence can come from packet captures such as PCAP and PCAPNG files, firewall logs, IDS and IPS logs, DNS logs, proxy logs, authentication logs, VPN logs, DHCP logs, router and other network-device logs, wireless logs, and network-flow records.

A packet capture can provide detailed information about individual communications. A firewall log may record information such as source and destination addresses, ports, protocol, time, and whether traffic was allowed or blocked. Correlating these sources can help build a more complete timeline. Each source has its own visibility and limitations, so I should not assume that one record provides the entire picture.

## 3. Understanding Network Communication

Before analysing network traffic, I need to understand what is being communicated. Data is the information transmitted between systems. A protocol is a defined set of rules that allows systems to communicate and interpret exchanged information.

An IP address provides logical addressing at the network layer and helps identify the source and destination of network communication. A MAC address is associated with a network interface and is used for communication on a local link. It does not normally identify the final destination across the Internet because routers forward traffic using network-layer addressing.

A port is a transport-layer identifier associated with TCP or UDP communication. TCP port 443 is commonly associated with HTTPS, TCP port 22 with SSH, and UDP port 53 with DNS. These are conventional associations, not proof of the application protocol. A service can use a non-standard port, and traffic using a familiar port is not automatically legitimate.

## 4. Frames, Packets and Segments

Network data is encapsulated as it moves through protocol layers. A simplified representation is:

**Ethernet frame → IP packet → TCP segment → application data**

A frame is a data-link-layer protocol data unit. An IP packet is a network-layer protocol data unit. A TCP segment is a transport-layer protocol data unit. The TCP payload can contain application-layer data or another protocol's data.

This structure is important when using Wireshark because the application can display and decode the different protocol layers within a captured frame.

## 5. TCP and UDP

TCP stands for Transmission Control Protocol. It is a connection-oriented transport protocol that provides a reliable, ordered byte-stream service. It uses sequence numbers, acknowledgements, retransmission, connection state, and control flags. These mechanisms can help me examine whether a connection was attempted, established, reset, closed, or involved retransmissions.

UDP stands for User Datagram Protocol. It is connectionless and does not provide TCP's built-in mechanisms for reliable delivery, ordering, and retransmission. UDP is not automatically suspicious. It is used by legitimate services, including DNS and many other applications.

## 6. TCP Three-Way Handshake

One important TCP concept is the three-way handshake:

**SYN → SYN-ACK → ACK**

The client sends a SYN to initiate the connection and synchronize sequence-number information. The server responds with a SYN-ACK, acknowledging the client's SYN and providing its own sequence information. The client then sends an ACK acknowledging the server's SYN. After this exchange, the TCP connection is established.

If I observe only a SYN, I can establish that a TCP connection attempt was initiated. If I observe the SYN, SYN-ACK, and final ACK in the relevant direction and connection context, I can establish that the handshake completed. A missing SYN-ACK does not automatically prove malicious activity. Filtering, routing problems, server availability issues, and packet loss are possible explanations.

## 7. The TCP Five-Tuple

A network flow can be described using five values: source IP address, source port, destination IP address, destination port, and transport protocol. For example:

`192.168.10.25:49152 → 203.0.113.50:443 TCP`

This identifies the endpoints, ports, and transport protocol involved in the observed communication. The five-tuple is useful for distinguishing one flow from another.

## 8. TCP Streams and Session Reconstruction

Individual packets often represent only pieces of a communication. A TCP stream represents the ordered TCP data associated with a particular TCP connection. Wireshark's Follow TCP Stream feature can present the stream in a more reconstructed form, which is useful when examining a conversation rather than isolated packets.

A TCP connection is not necessarily the same as an entire application session. An application session may involve several communications, such as DNS resolution followed by TCP and TLS communication. Following a TCP stream does not automatically decrypt TLS application data. Without suitable keying material, I may still observe metadata and TLS-related information while the protected application content remains encrypted.

## 9. Packet Capture and PCAP

Packet capture means recording network traffic visible from a particular capture point or network interface. PCAP and PCAPNG are common formats for storing captured traffic.

The capture location is important. Capturing traffic on my workstation does not mean that I will automatically see communications between other computers. What I can observe depends on the capture point, network topology, switching and routing behaviour, and the visibility provided by the network.

Promiscuous mode can allow a network interface to accept frames that are not specifically addressed to that interface. However, it does not cause the interface to receive all traffic on a switched network. The network infrastructure still determines which frames reach the interface.

## 10. Wireshark's Main Areas

The Packet List displays individual packets and summary information such as packet number, time, source, destination, protocol, length, and a brief information field. The Packet Details pane shows Wireshark's decoded interpretation of the selected packet. I can expand layers such as Frame, Ethernet, IP, TCP or UDP, and application-layer protocols.

The Packet Bytes pane shows the raw bytes of the selected packet in hexadecimal and ASCII representation. Together, these areas provide a progression from a high-level packet summary to decoded protocol fields and the underlying bytes.

## 11. Capture Filters and Display Filters

A capture filter is applied during live packet capture and determines which traffic is collected and stored. A restrictive capture filter can exclude traffic that may later prove important. If traffic was never captured, it generally cannot be recovered from that capture file.

A display filter is applied to traffic that has already been captured. It controls which packets are currently shown without deleting the hidden packets from the capture. Display filters are therefore useful during analysis because I can narrow a large capture while retaining the original captured data.

## 12. Starting With an Investigative Question

I should not simply open a large PCAP and randomly inspect packets. I should begin with an investigative question. For example, I might ask whether a workstation communicated with a particular IP address, which DNS queries it made, whether it established TCP connections with external systems, or what happened inside a particular TCP connection.

The question determines which evidence I need to examine and helps me select suitable filters. If a capture contains traffic from many devices, using the relevant workstation's IP address can narrow the analysis and provide a more focused view.

## 13. DNS Fundamentals

DNS stands for Domain Name System. It provides information that allows systems to locate services using names, commonly by resolving domain names to IP addresses.

A client may send a query to a recursive DNS resolver. If the resolver has a valid cached answer, it may return that answer without performing a new external lookup. Otherwise, it may contact other DNS infrastructure to obtain the information. Caching can make repeated lookups faster and means that not every query requires a fresh interaction with an authoritative server.

## 14. Recursive and Authoritative DNS Servers

A recursive DNS resolver receives DNS requests from clients and performs the resolution process on their behalf. An authoritative DNS server provides authoritative DNS information for a domain.

A simplified resolution path can involve a client, a recursive resolver, and one or more authoritative DNS servers. The resolver may already have the required information in its cache, so the exact sequence of network exchanges can vary.

## 15. DNS Queries and DNS Responses

A DNS query is a request for information, while a DNS response contains the result or other response information. For example, a workstation may ask which IPv4 address is associated with `updates.company.com`. A response may contain an A record associating that name with `203.0.113.50`.

The query tells me what information the client requested. The response tells me what information was returned. If I see only the query, I cannot assume what answer was returned or whether resolution succeeded. If I see the corresponding response, I can examine its records and response status.

## 16. DNS Record Types

An A record associates a hostname with an IPv4 address. An AAAA record associates a hostname with an IPv6 address. A CNAME record identifies an alias for another domain name. An MX record identifies mail exchangers for a domain. An NS record identifies authoritative name servers. A TXT record contains text data associated with a domain and has several legitimate uses.

A and AAAA records can provide IP addresses for further investigation, but their presence alone does not establish that a client subsequently connected to those addresses.

## 17. DNS as a Forensic Investigation Starting Point

DNS can provide an important starting point for investigating network activity. If I observe a workstation querying `suspicious-domain.example`, I can establish that the workstation made that query, assuming the capture and attribution are reliable.

The query alone does not establish that the domain is malicious, that the query succeeded, that the workstation connected to the domain, that data was exchanged, or that the workstation was compromised. If I also observe a DNS response associating the domain with `203.0.113.50`, I can establish that the observed response provided that address at that point in the exchange. I can then investigate whether the workstation communicated with the returned IP.

## 18. DNS-to-TCP Investigation Chain

A useful investigation pattern is:

**DNS query → DNS response → resolved IP → connection attempt → TCP handshake → application communication**

For example, a workstation at `192.168.10.25` may query its DNS server for `updates.example.com`. The observed response may associate that name with `198.51.100.20`. The workstation may then send a TCP SYN to that IP. This establishes a connection attempt.

If the destination responds with SYN-ACK and the workstation returns the final ACK, the observed three-way handshake establishes that a TCP connection was formed. Further application-layer evidence is needed to determine what communication took place after the handshake.

This sequence is stronger than relying on a DNS query alone, but each stage must be verified in the capture and correlated using the relevant addresses, ports, timestamps, and protocol details.

## 19. What I Can and Cannot Conclude

If I observe a DNS query, a corresponding response, a TCP SYN, a SYN-ACK, and the final ACK, I can establish that the workstation queried the domain, that the response associated the domain with an IP address, that the workstation initiated a TCP connection attempt to that address, and that the TCP handshake completed.

I cannot automatically conclude that the destination was malicious, that the workstation was compromised, that malware was downloaded, that data was exfiltrated, that credentials were exchanged, or that the communication was legitimate. Those conclusions require additional evidence, such as application-layer information, endpoint artefacts, security alerts, or corroborating logs.

## 20. Port Numbers Are Evidence, Not Proof

If I observe `192.168.10.25:49152 → 203.0.113.50:443 TCP`, I can identify the destination port as 443. Port 443 is conventionally associated with HTTPS, but the port number alone does not prove that the application protocol is HTTPS. Likewise, encrypted traffic is not automatically legitimate.

I should examine additional evidence where available, including TLS information, application-layer protocol indicators, DNS activity, destination details, timing, communication frequency, packet sizes, firewall logs, IDS or IPS alerts, and endpoint evidence.

## 21. A Suspicious Domain Does Not Automatically Mean Compromise

I should not conclude that a computer is compromised simply because I observe an unusual or suspicious domain. The domain may belong to legitimate software, antivirus or security software, software-update infrastructure, advertising or tracking infrastructure, a corporate application, a content delivery network, or another legitimate service.

Even if the workstation connects to the domain, I still need context. I should establish which host made the query, when it occurred, what response was returned, whether the host connected to the returned IP, which port and protocol were involved, how frequently communication occurred, and whether other evidence supports a compromise hypothesis. A suspicious domain is an investigative lead, not proof of compromise.

## 22. A Practical Forensic Mindset

The approach I am developing is:

**Ask a question → identify relevant evidence → analyse the evidence → correlate evidence → establish what is known → identify what remains unknown → examine additional evidence → reach a supported conclusion**

For example, if I want to determine whether a workstation communicated with an external destination after querying a particular domain, I would examine the DNS query, its response, the returned IP address, subsequent connection attempts, and any application-layer communication. Firewall, IDS or IPS, endpoint, and authentication logs may provide corroborating evidence.

This approach is more reliable than deciding what happened based on one unusual packet.

## 23. What I Need to Learn Next

The next stage of my Network Forensics study is to move from these foundations into practical Wireshark investigation. I need to practise identifying DNS traffic, distinguishing queries from responses, reading DNS packet details, identifying A and AAAA records, and following a resolved IP into subsequent network traffic.

I also need to develop the ability to build a forensic timeline from DNS and TCP evidence, analyse suspicious DNS behaviour, correlate packet evidence with firewall and other logs, reconstruct application communications, and identify traffic patterns that may warrant further investigation.

My objective is not simply to label traffic as suspicious. I want to explain what happened, which evidence supports that interpretation, what remains uncertain, and what additional evidence would be required to support a stronger conclusion.

## Key Takeaways

Network traffic can provide valuable digital forensic evidence, but the evidence available depends on the capture point and collection method. Packet captures preserve details of observed communications, while logs from firewalls, DNS services, endpoints, and other systems can provide complementary information.

A TCP SYN indicates a connection attempt. A completed SYN, SYN-ACK, and ACK exchange indicates that the TCP handshake completed. TCP streams can help reconstruct the ordered data associated with a connection. Capture filters affect what is collected, whereas display filters affect what is shown from an existing capture.

DNS queries show what information a client requested, while DNS responses show what information was returned. A DNS query does not prove that a connection occurred. A DNS response may provide an IP address that can be investigated in subsequent traffic. A port number is a clue rather than proof of application identity, and a suspicious domain is an investigative lead rather than automatic proof of compromise.

Strong forensic conclusions require context, careful correlation, and sufficient corroborating evidence.

## Conclusion

Studying network forensics has helped me understand that network traffic should be treated as evidence that must be interpreted carefully. I have learned to move from individual observations toward a reconstructed sequence of events.

Instead of simply saying that a computer visited a suspicious website, I should explain what the packet capture actually shows. For example, the workstation queried a domain, received a DNS response, obtained an IP address, initiated a TCP connection, completed the TCP handshake, and may then have exchanged application data. Each statement must be supported by the corresponding evidence.

This evidence-based approach is the foundation I will use as I continue into practical Wireshark analysis, firewall and log correlation, session reconstruction, and the investigation of network traffic for signs of compromise.
