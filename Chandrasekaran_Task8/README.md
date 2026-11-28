# Task 8: Capture Network Traffic with Wireshark

**Name:** Chandrasekaran

## 1. Objective
The goal of this task is to capture live network traffic on my own Kali Linux
virtual machine using Wireshark and to study what the packets contain.

I applied display filters to separate HTTP, DNS and TCP traffic, examined a
TCP three-way handshake (SYN, SYN-ACK, ACK), and found a packet that carries
unencrypted data. I then used these findings to explain why plain HTTP is
unsafe and how HTTPS protects against eavesdropping.

All traffic was captured only on my own lab machine, with a local DVWA
instance as the target.

## 2. Installation and Permissions
Wireshark 4.6.4 on Kali. You chose Yes to let non-root users capture, and added yourself to the wireshark group.

## 3. How I Captured Traffic
Interface "any", capture filter, duration of 2+ minutes, the commands you ran, the DVWA login.

## 4. Filters and Findings
### http
### dns
### tcp

## 5. TCP Three-Way Handshake
Explain SYN, SYN-ACK and ACK with your packet numbers.

## 6. Unencrypted Data Found
What the DVWA login POST showed in plain text.

## 7. Why HTTP Is Dangerous and How HTTPS Helps

## 8. Glossary
- Packet:
- Protocol:
- Port:
- Payload:
- Handshake:

## 9. Screenshots
![HTTP filter](screenshots/01_http_filter.png)
![DNS filter](screenshots/02_dns_filter.png)
![TCP filter](screenshots/03_tcp_filter.png)
![TCP handshake](screenshots/04_tcp_handshake.png)
![Unencrypted login](screenshots/05_unencrypted_login.png)
![HTTP GET](screenshots/06_http_get_unencrypted.png)
