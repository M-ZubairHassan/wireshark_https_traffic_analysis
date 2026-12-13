# HTTPS Network Traffic Analysis Using Wireshark

## Project Overview

This project focuses on practical network traffic analysis using **Wireshark**, a network protocol analyzer. The objective is to understand how devices communicate over a network by capturing, filtering, and examining network packets.

The project covers DNS resolution, HTTP and HTTPS communication, TCP connection establishment and termination, TCP flags, retransmissions, TLS handshakes, and encrypted application data.

## Objectives

- Understand network packet capture and protocol analysis.
- Examine DNS queries and responses, including IPv4 and IPv6 records.
- Analyze TCP connections and three-way handshakes.
- Identify and understand common TCP flags (SYN, ACK, FIN, RST, PSH, URG).
- Investigate TCP retransmissions and connection termination.
- Examine HTTP requests and responses.
- Inspect TLS handshakes, supported versions, and cipher suites.
- Understand encrypted HTTPS application traffic.
- Practise Wireshark display filters for network investigation.

## Tools and Technologies

- **Wireshark** – Network packet capture and protocol analysis.
- **cURL** – Generating HTTP and HTTPS requests.
- **Command Prompt** – Running network diagnostic commands.
- **TCP/IP** – Network communication protocols.
- **DNS** – Domain name resolution.
- **HTTP/HTTPS** – Web communication.
- **TLS** – Secure communication and encryption.

## Practical Activities

| Activity | Description |
|---|---|
| Packet Capture | Captured network traffic using Wireshark. |
| IP Address Analysis | Identified incoming and outgoing traffic using IP filters. |
| TCP Port Analysis | Examined HTTPS communication over TCP port 443. |
| TCP Three-Way Handshake | Identified SYN, SYN-ACK, and ACK packets. |
| TCP Flags Analysis | Examined SYN, ACK, FIN, RST, PSH, and URG flags. |
| DNS Analysis | Investigated DNS queries, responses, A and AAAA records, TTL, and response codes. |
| HTTP Analysis | Examined HTTP GET and HEAD requests, response headers, and readable content. |
| HTTPS and TLS Analysis | Inspected Client Hello, Server Hello, SNI, supported TLS versions, and cipher suites. |
| TCP Stream Analysis | Examined sequence numbers, acknowledgment numbers, and retransmissions. |
| Network Traffic Investigation | Investigated DNS, mDNS, TCP connections, and network traffic patterns. |
| Final Traffic Analysis | Combined DNS, TCP, TLS, and connection termination analysis in a practical capture. |

## Wireshark Display Filters

The following display filters were practised during the project.

| Display Filter | Purpose |
|---|---|
| `ip` | Display IPv4 packets |
| `tcp` | Display TCP packets |
| `udp` | Display UDP packets |
| `dns` | Display DNS packets |
| `tls` | Display TLS packets |
| `ip.addr == <IP>` | Filter traffic involving a specific IP address |
| `ip.src == <IP>` | Filter packets by source IP |
| `ip.dst == <IP>` | Filter packets by destination IP |
| `tcp.port == 443` | Display TCP traffic involving port 443 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Identify TCP SYN packets |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Identify TCP SYN-ACK packets |
| `tcp.flags.fin == 1` | Identify TCP FIN packets |
| `tcp.flags.reset == 1` | Identify TCP RST packets |
| `tcp.flags.push == 1` | Identify TCP PSH packets |
| `tcp.flags.urg == 1` | Identify TCP URG packets |
| `tcp.analysis.retransmission` | Identify TCP retransmissions |
| `tcp.analysis.duplicate_ack` | Identify duplicate TCP acknowledgments |
| `tls.handshake.type == 1` | Identify TLS Client Hello messages |
| `tls.handshake.type == 2` | Identify TLS Server Hello messages |
| `tls.app_data` | Identify TLS application data |
| `tcp.stream eq N` | Display packets belonging to a specific TCP stream |

## Key Findings and Learning Outcomes

- Identified DNS A and AAAA records and examined their returned IPv4 and IPv6 addresses.
- Examined DNS response codes and TTL values.
- Verified TCP connection establishment through SYN, SYN-ACK, and ACK packets.
- Identified TCP control flags and examined connection behavior.
- Captured HTTP requests and inspected readable HTTP response content.
- Identified TLS Server Name Indication (SNI) in Client Hello messages.
- Examined TLS 1.2 and TLS 1.3 support and verified TLS 1.3 negotiation.
- Identified the negotiated cipher suite `TLS_AES_256_GCM_SHA384`.
- Inspected encrypted TLS application data.
- Examined TCP sequence numbers, acknowledgment numbers, and retransmission packets.
- Investigated graceful TCP connection termination using FIN and ACK flags.
- Used Wireshark filters to investigate DNS, TCP, TLS, and network traffic behavior.

## Screenshots

Practical analysis screenshots are available in the [`screenshots`](screenshots/) directory.

The screenshots provide visual evidence of packet capture, DNS analysis, TCP handshakes, TCP flags, HTTP communication, TLS negotiation, encrypted data, and TCP connection analysis.

## Project Status

**Completed** – Practical exercises covering network packet capture, protocol analysis, DNS, TCP, HTTP, HTTPS, and TLS have been completed and documented.

## Disclaimer

This project is intended for educational purposes. Network traffic was captured and analyzed only on authorized systems and networks. Sensitive packet captures, personal information, and private network data are not included in the public repository.
