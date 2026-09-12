# ⬇️ Download & Install

Session Sniffer runs on **Windows** and **Linux** (Ubuntu 22.04+ / Debian-based x64).

---

## 🪟 Windows

The simplest way to get Session Sniffer running on Windows is to grab the latest pre-built standalone executable — no Python or manual dependencies required.

[**Download Session_Sniffer.exe**](https://github.com/BUZZARDGTA/Session-Sniffer/releases/latest/download/Session_Sniffer.exe)

> [!IMPORTANT]
> **Requirements**: Windows 10 or 11 (x64) and **[Npcap](https://npcap.com/)** for network packet capture. You will be prompted to install Npcap automatically on first launch if it is not already installed.

Looking to run or build from source on Windows? See the **[Building from Source](Building-from-Source)** page.

---

## 🐧 Linux (Ubuntu / Debian)

On Linux, Session Sniffer runs directly from source using Python 3.14.

### Prerequisites

Install `libpcap` and development headers:

```bash
sudo apt update
sudo apt install libpcap-dev
```

### Setup & Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
   cd Session-Sniffer
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv --upgrade-deps .venv
   source .venv/bin/activate
   ```

3. **Install the package and dependencies:**
   ```bash
   pip install -e .
   ```

4. **Grant capture capabilities to Python:**
   Packet sniffing requires `CAP_NET_RAW` and `CAP_NET_ADMIN` capabilities:
   ```bash
   sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
   ```

5. **Launch Session Sniffer:**
   ```bash
   python -m session_sniffer
   ```

> [!TIP]
> For more detailed building and development information, check the **[Building from Source](Building-from-Source)** page.

---
