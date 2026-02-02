# Wireshark Network Traffic Analysis & Security Investigation

# Project Overview
This project demonstrates hands-on network traffic analysis using Wireshark. The goal was to understand how data moves across a network, identify common protocols, analyze encrypted vs unencrypted traffic, and detect security risks such as credential exposure and reconnaissance-like behavior.

The analysis was performed on a Windows 11 system using live network traffic.



# Objectives
- Capture and analyze live network traffic
- Identify common protocols (DNS, TCP, UDP, HTTP, TLS)
- Understand packet structure and payload visibility
- Compare encrypted vs unencrypted web traffic
- Detect suspicious traffic patterns from a defensive (SOC) perspective



# Tools Used
- Wireshark
- Windows & Linux
- Command Prompt
- Git & GitHub



## Analysis Breakdown

# DNS Traffic Analysis
- Captured DNS queries and responses
- Identified domain name resolution and corresponding IP addresses
- Demonstrated how DNS operates in plaintext


# TCP & UDP Traffic Analysis
- Analyzed TCP conversations and connection behavior
- Reviewed UDP traffic patterns used in lightweight protocols
- Observed session duration, packet counts, and connection frequency


# HTTP Unencrypted Traffic & Credential Exposure
- Captured HTTP POST requests
- Identified plaintext payload data in unencrypted HTTP traffic
- Demonstrated how credentials can be exposed over insecure protocols

# HTTPS / TLS Encrypted Traffic
- Analyzed TLS handshakes and encrypted application data
- Verified that payload data is unreadable due to encryption
- Compared encrypted vs unencrypted traffic behavior



# Packet-Level Analysis
- Inspected individual packets across OSI layers
- Reviewed Ethernet, IP, TCP/UDP, and application-layer details
- Understood how payloads are encapsulated and transmitted


# Protocol Hierarchy & Traffic Composition
- Used Wireshark’s Protocol Hierarchy view
- Identified traffic distribution across protocols
- Observed dominance of TLS in modern network communication


# Security Takeaways
- Unencrypted protocols expose sensitive data in plaintext
- TLS encryption protects payload data from interception
- Traffic patterns, timing, and connection behavior are critical for detecting suspicious activity
- Analysts often rely on metadata and behavior rather than payload inspection
