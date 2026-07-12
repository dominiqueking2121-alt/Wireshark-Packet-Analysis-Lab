# Wireshark Packet Analysis Lab

Network traffic ingestion, deep-packet inspection (DPI), protocol hierarchy analysis, and forensic threat isolation. This project documents live traffic capture, display filtering optimization, and session stream reconstruction.

## Project Deliverables
* **[Click here to view my full Technical Lab Report (PDF)](wireshark_packet_analysis_report.pdf)**

---

## Project Walkthrough & Technical Milestones

### Phase 1: Interface Binding & Live Ingestion Baseline
The network analyzer was bound to the active local network interface card (NIC) layer. Promiscuous mode was initialized to establish a raw packet ingestion baseline, capturing real-time frame layer data traversing the local segment.

![01 Interface Selection](wireshark_interface_selection.png)
![02 Live Packet Capture 1](wireshark_live_packet_capture1.png)
![03 Live Packet Capture 2](wireshark_live_packet_capture2.png)
![04 Live Packet Capture 3](wireshark_live_packet_capture3.png)

### Phase 2: Transport Layer Filtering & Handshake Analysis
Targeted display filters were built and deployed to isolate specific transport layer communications. Transmission Control Protocol (TCP) streams were audited to verify the successful execution of the three-way handshake and analyze segment attributes across the session.

![05 TCP Handshake Filter](wireshark_tcp_handshake_filter.png)
![06 TCP Layer Analysis](wireshark_tcp_layer_analysis.png)

### Phase 3: Application Protocol Auditing & Payload Analysis
Advanced display filtering logic was applied to segment out Application Layer protocols, specifically focusing on Domain Name System (DNS) traffic patterns. Hexadecimal byte structures and raw payload contents were dissected to ensure data integrity and audit for unauthorized data exfiltration signatures.

![07 DNS Protocol Filter](wireshark_dns_protocol_filter.png)
![08 DNS Payload Analysis](wireshark_dns_payload_analysis.png)
