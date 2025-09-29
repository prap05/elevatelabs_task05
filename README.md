# Task 5: Capture and Analyze Network Traffic Using Wireshark

## 📌 Objective

Capture live network packets using Wireshark and analyze basic protocols such as DNS, TCP, ICMP, and HTTPS.

---

## 🛠 Tools Used

- **Wireshark** (Free, open-source network protocol analyzer)
- Operating System: Windows/Linux (any supported OS)
- Network: Active Wi-Fi/Ethernet connection

---

## 📖 Steps Performed

1. Installed Wireshark from [https://www.wireshark.org/](https://www.wireshark.org/).
2. Selected the **active Wi-Fi adapter** and started packet capture.
3. Generated traffic by:
   - Browsing different websites.
   - Running `ping google.com` in the terminal.
4. Stopped capture after ~1 minute.
5. Applied filters (`dns`, `tcp`, `icmp`, `udp`) to analyze different protocols.
6. Exported the capture as **`capture.pcap`**.
7. Wrote this short analysis report.

---

## 🔍 Protocols Identified

### 1. **DNS (Domain Name System)**

- Protocol: UDP
- Example: `Standard query A google.com`
- Role: Resolves domain names into IP addresses.

### 2. **TCP (Transmission Control Protocol)**

- Protocol: TCP
- Example: TCP Handshake (`SYN → SYN, ACK → ACK`)
- Role: Reliable, connection-oriented communication for HTTP/HTTPS.

### 3. **ICMP (Internet Control Message Protocol)**

- Protocol: ICMP
- Example: `Echo (ping) request` and `Echo reply`
- Role: Used for testing connectivity (e.g., ping command).

### 4. **HTTPS / TLS (Encrypted Traffic)**

- Protocol: TCP + TLS
- Example: Encrypted packets when browsing HTTPS websites.
- Role: Provides secure communication over the web.

---

## 📂 Deliverables

- `capture.pcap` → Packet capture file.
- `README.md` → This report.
- Screenshots (optional but recommended) showing filtered packets in Wireshark.

---

## 📊 Outcome

- Learned how to **capture live network traffic** using Wireshark.
- Understood how to **filter and analyze packets** by protocol.
- Identified multiple protocols and their role in real-world networking.
- Gained hands-on **packet analysis and troubleshooting skills**.

---

## 📌 Submission

Upload this repo with:

- `capture.pcap`
- `README.md`
- (Optional) Screenshots of Wireshark analysis
