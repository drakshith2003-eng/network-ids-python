# 🛡️ network-ids-python

> **Host-based Network Intrusion Detection System using Python & Scapy**

A lightweight, real-time Network Intrusion Detection System (NIDS) that monitors network traffic on your machine, detects suspicious activity, and alerts you to potential threats — built entirely with Python and Scapy.

---

## 📌 Features

- 🔍 **Real-time Packet Sniffing** — Captures live network traffic using Scapy
- 🚨 **Intrusion Detection** — Detects common attacks such as:
  - Port Scans
  - SYN Flood attacks
  - ICMP Flood (Ping of Death)
  - ARP Spoofing
- 📝 **Logging** — All detected threats are logged with timestamps
- 🖥️ **Host-based Monitoring** — Runs directly on your machine without external hardware

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| Scapy | Packet capture & analysis |
| Logging | Threat logging |

---

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/drakshith2003-eng/network-ids-python.git
cd network-ids-python
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

Or manually:
```bash
pip install scapy
```

### 3. Run the IDS (Admin/Root required)
```bash
# Linux / Mac
sudo python3 main.py

# Windows (run as Administrator)
python main.py
```

---

## 🚀 Usage

Once running, the IDS will:
1. Start sniffing packets on your active network interface
2. Analyze each packet for suspicious patterns
3. Print alerts to the console when threats are detected
4. Log all events to `ids_log.txt`

**Example Output:**
```
[INFO]  Monitoring started on interface: eth0
[ALERT] SYN Flood detected from 192.168.1.105
[ALERT] Port Scan detected from 10.0.0.22
[INFO]  Threat logged to ids_log.txt
```

---

## 📁 Project Structure

```
network-ids-python/
│
├── main.py              # Entry point — starts the IDS
├── sniffer.py           # Packet capture using Scapy
├── detector.py          # Detection rules & logic
├── logger.py            # Logging module
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation
```

---

## 🔐 Detection Rules

| Attack Type | Detection Method |
|-------------|-----------------|
| Port Scan | Multiple SYN packets to different ports from same IP |
| SYN Flood | High volume of SYN packets in short time |
| ICMP Flood | Large number of ICMP Echo requests |
| ARP Spoofing | Duplicate ARP replies for same IP |

---

## ⚠️ Disclaimer

This tool is intended for **educational and authorized security testing purposes only**. Do not use it on networks you do not own or have explicit permission to monitor. Unauthorized network monitoring may be illegal.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Drakshith** — [@drakshith2003-eng](https://github.com/drakshith2003-eng)

---

⭐ If you found this project helpful, please give it a star!
