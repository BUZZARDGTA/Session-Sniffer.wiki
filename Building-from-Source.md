# 🐍 Running from Source (using a virtual environment)

Use this method if you want to run the application directly from the Python source code on Windows or Linux.

## Prerequisites

- **Python**: Python 3.14 (see `pyproject.toml`)
- **Packet Capture Driver / Library**:
  - **Windows**: [Npcap](https://npcap.com/)
  - **Linux**: `libpcap` (`sudo apt install libpcap-dev`) and file capabilities:
    ```bash
    sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
    ```

---

## ⚡ Development with uv (Recommended)

[uv](https://docs.astral.sh/uv/) is the recommended dependency and virtual-environment manager for development. It automatically creates and manages `.venv`, locks dependencies via `uv.lock`, and installs development tools.

### 🪟 Windows Setup

**1. Clone the repository**

```cmd
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**2. Sync dependencies and run**

From the repository root:

```cmd
uv sync --extra dev
uv run python -m session_sniffer
```

---

### 🐧 Linux (Ubuntu / Debian) Setup

**1. Install system dependencies**

```bash
sudo apt update
sudo apt install libpcap-dev
```

**2. Clone the repository**

```bash
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**3. Sync dependencies**

```bash
uv sync --extra dev
```

**4. Grant raw capture capabilities to Python**

```bash
sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
```

**5. Run the application**

```bash
uv run python -m session_sniffer
```

---

## 📦 Manual Setup (venv and pip)

If you prefer not to use `uv`, you can manually create a virtual environment and install the package with `pip`.

### 🪟 Windows Setup

**1. Clone the repository**

```cmd
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**2. Create a virtual environment**

```cmd
python -m venv --upgrade-deps .venv
```

**3. Install the project and its dependencies**

```cmd
.venv\Scripts\pip install -e .
```

**4. Run the application**

```cmd
.venv\Scripts\python -m session_sniffer
```

---

### 🐧 Linux (Ubuntu / Debian) Setup

**1. Install system dependencies**

```bash
sudo apt update
sudo apt install libpcap-dev
```

**2. Clone the repository**

```bash
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**3. Create a virtual environment**

```bash
python3 -m venv --upgrade-deps .venv
source .venv/bin/activate
```

**4. Install the project and its dependencies**

```bash
pip install -e .
```

**5. Grant raw capture capabilities to Python**

```bash
sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
```

**6. Run the application**

```bash
python -m session_sniffer
```

---

# 🔨 Building Manually (PyInstaller)

Use this method to produce a standalone executable (`Session_Sniffer.exe` on Windows or `Session_Sniffer` binary on Linux) from the source code.

## Prerequisites

See the [Requirements](https://github.com/BUZZARDGTA/Session-Sniffer#%EF%B8%8F-requirements) section in the README.

---

### 🪟 Windows (x64)

**1. Navigate to the workflows directory**

The PyInstaller spec file and the build virtual environment live here:

```cmd
cd .github\workflows
```

**2. Create a virtual environment**

```cmd
python -m venv --upgrade-deps venv
```

**3. Install the project dependencies and PyInstaller**

```cmd
venv\Scripts\pip install "..\.."
venv\Scripts\pip install pyinstaller
```

**4. Build with PyInstaller**

```cmd
venv\Scripts\pyinstaller "Session_Sniffer.spec"
```

**5. Retrieve the output**

The compiled executable will be located at:

```
.github\workflows\dist\Session_Sniffer.exe
```

---

### 🐧 Linux (x64)

**1. Install system prerequisites**

```bash
sudo apt update
sudo apt install libpcap-dev
```

**2. Navigate to the workflows directory**

```bash
cd .github/workflows
```

**3. Create a virtual environment**

```bash
python3 -m venv --upgrade-deps venv
source venv/bin/activate
```

**4. Install project dependencies and PyInstaller**

```bash
pip install "../.."
pip install pyinstaller
```

**5. Build with PyInstaller**

```bash
pyinstaller "Session_Sniffer.spec"
```

**6. Retrieve the output and grant permissions**

The compiled executable will be located at:

```
.github/workflows/dist/Session_Sniffer
```

Grant capture permissions to the standalone binary:

```bash
sudo setcap cap_net_raw,cap_net_admin=eip .github/workflows/dist/Session_Sniffer
```

Launch the compiled application:

```bash
./.github/workflows/dist/Session_Sniffer
```

---
