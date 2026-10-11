# ⬇️ Download & Install

Session Sniffer runs on **Windows**, **Linux** (Ubuntu 22.04+ / Debian-based x64), and **macOS** (14+ / Apple Silicon ARM64).

---

## 🪟 Windows

The simplest way to get Session Sniffer running on Windows is to grab the latest pre-built standalone executable — no Python or manual dependencies required.

[**Download Session_Sniffer.exe**](https://github.com/BUZZARDGTA/Session-Sniffer/releases/latest/download/Session_Sniffer.exe)

> [!IMPORTANT]
> **Requirements**: Windows 10 or 11 (x64) and **[Npcap](https://npcap.com/)** for network packet capture. You will be prompted to install Npcap automatically on first launch if it is not already installed.

Looking to run from source? See the **[Running from Source](Running-from-Source)** page, or compile manually on the **[Building from Source](Building-from-Source)** page.

---

## 🐧 Linux (Ubuntu / Debian)

The simplest way to get Session Sniffer running on Linux is to grab the latest pre-built standalone executable — no Python or manual dependencies required.

[**Download Session_Sniffer**](https://github.com/BUZZARDGTA/Session-Sniffer/releases/latest/download/Session_Sniffer)

> [!IMPORTANT]
> **Requirements**: Ubuntu 22.04+ / Debian-based (x64) and **`libpcap`** (`sudo apt install libpcap-dev`).
>
> Make the binary executable and grant raw capture capabilities before launching:
> ```bash
> chmod +x Session_Sniffer
> sudo setcap cap_net_raw,cap_net_admin=eip Session_Sniffer
> ./Session_Sniffer
> ```

Looking to run from source? See the **[Running from Source](Running-from-Source)** page, or compile manually on the **[Building from Source](Building-from-Source)** page.

---

## 🍎 macOS (Apple Silicon)

The simplest way to get Session Sniffer running on macOS is to grab the latest pre-built standalone executable — no Python or manual dependencies required.

[**Download Session_Sniffer_macOS**](https://github.com/BUZZARDGTA/Session-Sniffer/releases/latest/download/Session_Sniffer_macOS)

> [!IMPORTANT]
> **Requirements**: macOS 14+ (ARM64 / Apple Silicon). macOS includes **`libpcap`** by default.
>
> Make the binary executable and grant read and write permissions to BPF packet capture devices before launching:
> ```bash
> chmod +x Session_Sniffer_macOS
> sudo chmod 666 /dev/bpf*
> ./Session_Sniffer_macOS
> ```
> *Tip*: Alternatively, install Wireshark's **ChmodBPF** package to retain BPF capture device permissions across reboots.

Looking to run from source? See the **[Running from Source](Running-from-Source)** page, or compile manually on the **[Building from Source](Building-from-Source)** page.

---
