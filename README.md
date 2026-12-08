# HTTPS Network Traffic Analysis Using Wireshark

## Project Overview

This project focuses on practical network traffic analysis using **Wireshark**, a network protocol analyzer. The objective is to understand how devices communicate over a network by capturing and examining packets.

The project explores DNS queries, TCP connections, TCP flags, TLS handshakes, and encrypted HTTPS communication.

## Objectives

- Understand network packet capture and protocol analysis.
- Examine DNS queries and responses.
- Analyze TCP three-way handshakes and connection termination.
- Understand common TCP flags (SYN, ACK, FIN, RST, PSH, URG, ECE, CWR).
- Inspect TLS handshakes and HTTPS communication.
- Practise Wireshark capture and display filters.

## Tools and Technologies

- **Wireshark** – Network packet capture and protocol analysis.
- **TCP/IP** – Understanding network communication.
- **DNS** – Domain name resolution analysis.
- **TLS/HTTPS** – Encrypted web communication analysis.

## Practical Activities

| Activity | Description |
|---|---|
| Packet Capture | Capturing network traffic using Wireshark |
| DNS Analysis | Examining DNS queries and responses |
| TCP Analysis | Investigating TCP connections and three-way handshakes |
| TCP Flags | Identifying TCP control flags |
| TLS Analysis | Examining Client Hello, Server Hello, and negotiated TLS versions |
| Display Filters | Filtering packets by protocol, IP address, and port |

## Wireshark Display Filters

Some filters practised during this project:

| Display Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `tcp` | Display TCP packets |
| `udp` | Display UDP packets |
| `tls` | Display TLS packets |
| `tcp.flags.syn == 1` | Identify packets with SYN set |
| `tcp.flags.ack == 1` | Identify packets with ACK set |
| `tcp.flags.fin == 1` | Identify packets with FIN set |
| `tcp.flags.reset == 1` | Identify packets with RST set |
| `ip.addr == 192.168.1.10` | Filter traffic involving a specific IP |
| `tcp.port == 443` | Display TCP traffic involving port 443 |

## Learning Outcomes

- Developed an understanding of network packet structure and communication.
- Practised examining DNS and TCP traffic.
- Learned how TCP connection establishment and termination work.
- Explored TLS handshake information and encrypted application traffic.
- Gained practical experience using Wireshark display and capture filters.

## Project Status

**In Progress** – Additional practical exercises, screenshots, packet analysis, and a final report will be added as the project develops.

## Disclaimer

This project is intended for educational purposes. Network traffic is captured and analyzed only on authorized systems and networks. Sensitive packet data and personal information are not included in the public repository.
