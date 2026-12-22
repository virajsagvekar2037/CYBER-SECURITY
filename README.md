# CYBER-SECURITY
# Cisco Packet Tracer Practicals – Report Index

Reports generated from nine `.pkt` files (Packet Tracer 9.0.1.0858 and 8.2.2.0400). Each folder has a `REPORT.md` and a copy of its source `.pkt`.

| Practical | Topic | Report | Source file |
|---|---|---|---|
| STATIC ROUTING | Routers and LAN routing | [REPORT](CISCO%20PACKET%20TRACER/STATICROUTING/REPORT.md) | `STATICROUTING.pkt` |
| DEFAULT ROUTING | Routers and default routes | [REPORT](CISCO%20PACKET%20TRACER/DEFAULTROUTING/REPORT.md) | `DEFAULTROUTE.pkt` |
| INTER-VLAN ROUTING | Router-on-a-stick | [REPORT](CISCO%20PACKET%20TRACER/INTERVLANROUTING/REPORT.md) | `INTERVLANROUTING.pkt` |
| DHCP WITH VLAN | Router DHCP and VLAN trunk | [REPORT](CISCO%20PACKET%20TRACER/DCHPWITHVLAN/REPORT.md) | `DHCPWITHVLAN.pkt` |
| DHCP WITHOUT VLAN | Router DHCP on one LAN | [REPORT](CISCO%20PACKET%20TRACER/DHCPWITHOUTVLAN/REPORT.md) | `DHCPWITHOUTVLAN.pkt` |
| STATIC NAT | One-to-one NAT | [REPORT](CISCO%20PACKET%20TRACER/STATICNAT/REPORT.md) | `STATICNAT.pkt` |
| PAT NAT | NAT overload | [REPORT](CISCO%20PACKET%20TRACER/PATNAT/REPORT.md) | `PATNAT.pkt` |

## How these reports were produced

- The `.pkt` files were decoded to read each device's saved **running-config**, PC IP settings, cabling, and the **command history** stored in the file.
- Configuration commands come from the saved running-config (cleaned of typos from the history).
- Ping results, routing tables, DHCP bindings and NAT tables are **not saved inside `.pkt` files**, so *Result* sections state only what the saved configuration supports. Anything needing a live check is marked `[Verify in Packet Tracer]`.

## Things to check before submitting

1. Confirm the dynamic routing behavior in the DYNAMIC ROUTING practical.
2. Confirm routing and addressing consistency before submitting the DEFAULT ROUTING practical.
3. Confirm cable types and serial DCE/DTE roles in the STATIC ROUTING practical.

# Wireshark Network Traffic Analysis

## Overview
This repository contains my Wireshark practical report documenting network traffic capture, protocol analysis, and packet inspection using Wireshark on Windows.

## Practicals Covered
1. **Live Network Traffic Capture** – Capturing and inspecting network packets.
2. **DNS Traffic Analysis** – Observing DNS queries and responses.
3. **TCP Traffic Analysis** – Inspecting TCP headers, ports, and SYN flags.
4. **HTTP Traffic Analysis** – Examining HTTP GET requests and responses.
5. **ICMP Traffic Analysis** – Analyzing Ping Echo Requests and Replies.
6. **ARP Traffic Analysis** – Observing ARP broadcast requests and replies.
7. **UDP Traffic Analysis** – Inspecting UDP packets and port 53 DNS traffic.

## Tools Used
- Wireshark
- Windows Command Prompt
- `nslookup`
- `curl`
- `ping`

## Key Learning Outcomes
- Understanding network protocols.
- Capturing and analyzing live packets.
- Using Wireshark display filters.
- Understanding TCP and UDP communication.
- Identifying DNS queries and responses.
- Analyzing IP and MAC address communication.

## Repository Contents
- `WIRESHARKPRACTICALREPORT.docx` – Complete practical report with observations and screenshots.

## Disclaimer
This project is created for educational purposes and network analysis practice. All captured traffic was from authorized lab activities, and sensitive local IP and MAC addresses have been redacted.

## NirSoft-Tools
A collection of six NirSoft network monitoring tools for analyzing network traffic, monitoring connected devices, checking open ports, DNS queries, network adapters, and connectivity on Windows.

## P-Net
