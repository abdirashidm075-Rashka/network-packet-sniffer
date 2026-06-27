# Network Security: Automated Packet Analysis Sniffer

## 📝 Description
This security application leverages Python's native `scapy` packet manipulation library to intercept and analyze network layer communication in real time. It monitors data flowing across active network interfaces, decodes core IPv4 header structures, and strips out routing vectors (Source and Destination IP addresses) alongside protocol flags (TCP/UDP/ICMP) for structural traffic monitoring.

## 🛠️ Features
* **Live Packet Interception:** Binds directly to network interface sockets using raw socket monitoring logic.
* **Protocol Header Decoding:** Maps numeric IP protocol field signatures to standard industry naming protocols.
* **Analyst Friendly Telemetry:** Delivers scannable, lightweight output structures to support threat hunting operations.

## 🚀 How to Run It

### Prerequisites
* Python 3.x installed.
* Python `scapy` library (`pip3 install scapy`).
* Root privileges are required to spin up raw network socket hooks.

### Execution
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/network-packet-sniffer.git](https://github.com/YOUR-USERNAME/network-packet-sniffer.git)
