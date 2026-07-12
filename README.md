# Wireshark Packet Analysis Lab

Network traffic ingestion, deep-packet inspection (DPI), protocol hierarchy analysis, and forensic threat isolation. This project documents live traffic capture, display filtering optimization, and session stream reconstruction.

## Project Deliverables
* **[Click here to view my full Technical Lab Report (PDF)](virtualization_and_network_remediation_lab.pdf)** *<!-- Replace filename with your exact Wireshark PDF name later -->*
* **[Download Raw Packet Capture (.pcapng)](your_file.pcapng)** *<!-- Replace filename with your exact pcap name later -->*

---

## Project Walkthrough & Technical Milestones

### Phase 1: Interface Binding & Live Ingestion Baseline
The network analyzer was bound to the active local network interface card (NIC). Promiscuous mode was initialized to establish a raw packet ingestion baseline, capturing real-time frame layer data traversing the segment.

*<!-- Insert Phase 1 Screenshot Here -->*

### Phase 2: Protocol Hierarchy & Traffic Distribution Analysis
A high-level structural audit was executed using the Protocol Hierarchy statistics tool. Network traffic distribution profiles were checked across the stack (Ethernet, IP, TCP, UDP, and Application layers) to identify anomalous bandwidth allocation or unexpected network behavior.

*<!-- Insert Phase 2 Screenshot Here -->*

### Phase 3: Display Filtering Logic & Stream Reconstruction
Targeted display filters were built and deployed to slice through background network noise. Using transport-layer stream reconstruction, individual TCP/HTTP sessions were compiled from raw disjointed packets into human-readable sequence dialogues for forensic auditing.

*<!-- Insert Phase 3 Screenshot Here -->*

### Phase 4: Forensic Anomaly Isolation & Artifact Extraction
Advanced forensic triage was applied to identify signatures of unencrypted credential transmissions, malicious payloads, or unauthorized network scans. Discovered data objects were safely isolated and exported out of the raw byte stream for threat documentation.

*<!-- Insert Phase 4 Screenshot Here -->*
