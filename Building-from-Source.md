# 🐍 Running from Source

Use this method if you want to run the application directly from the Python source code on Windows or Linux.

## 1. Prerequisites

- **Python**: Python 3.14 (see `pyproject.toml`)
- **Packet Capture Driver / Library**:
  - **Windows**: Install **[Npcap](https://npcap.com/)**
  - **Linux**: Install **`libpcap`**:
    ```bash
    sudo apt update && sudo apt install libpcap-dev
    ```

---

## 2. Clone the Repository

```bash
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

---

## 3. Setup & Run

### ⚡ Option A: With uv (Recommended)

[uv](https://docs.astral.sh/uv/) is the recommended dependency and virtual-environment manager for development. It automatically manages `.venv`, locks dependencies via `uv.lock`, and installs development tools.

From the repository root:

```bash
uv sync --extra dev
```

> [!NOTE]
> **Linux only**: Grant raw capture capabilities to Python in `.venv`:
> ```bash
> sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
> ```

Launch the application:

```bash
uv run python -m session_sniffer
```

---

### 📦 Option B: With standard venv and pip

If you prefer not to use `uv`, you can manually create a virtual environment and install dependencies:

#### 🪟 Windows Setup

```cmd
python -m venv --upgrade-deps .venv
.venv\Scripts\pip install -e .
.venv\Scripts\python -m session_sniffer
```

#### 🐧 Linux (Ubuntu / Debian) Setup

```bash
python3 -m venv --upgrade-deps .venv
source .venv/bin/activate
pip install -e .
sudo setcap cap_net_raw,cap_net_admin=eip $(readlink -f .venv/bin/python)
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
