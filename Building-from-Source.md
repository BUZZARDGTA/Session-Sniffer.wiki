# 🔨 Building from Source (PyInstaller)

Use this method to produce a standalone executable (`Session_Sniffer.exe` on Windows, `Session_Sniffer` binary on Linux, or `Session_Sniffer_macOS` binary on macOS) from the source code.

> [!TIP]
> Looking to run the application directly from source code instead of compiling an executable? See the **[Running from Source](Running-from-Source)** page.

## Prerequisites

See the [Download](https://github.com/BUZZARDGTA/Session-Sniffer#-download) section in the README and the **[Running from Source](Running-from-Source#1-prerequisites)** prerequisites.

---

### 🪟 Windows (x64)

**1. Navigate to the workflows directory**

The PyInstaller spec file and the build virtual environment live here:

```cmd
cd .github\workflows
```

**2. Create a virtual environment**

```cmd
python -m venv --upgrade-deps .venv
```

**3. Install the project dependencies and PyInstaller**

```cmd
.venv\Scripts\pip install "..\.."
.venv\Scripts\pip install pyinstaller==6.22.3
```

**4. Build with PyInstaller**

```cmd
.venv\Scripts\pyinstaller "Session_Sniffer.spec"
```

**5. Retrieve the output**

The compiled executable will be located at (`.github\workflows\dist\Session_Sniffer.exe` from the repository root):

```
dist\Session_Sniffer.exe
```

---

### 🐧 Linux (x64)

**1. Install system prerequisites**

```bash
sudo apt update
sudo apt install libpcap0.8 python3-venv
```

**2. Navigate to the workflows directory**

```bash
cd .github/workflows
```

**3. Create a virtual environment**

```bash
python3 -m venv --upgrade-deps .venv
```

**4. Install project dependencies and PyInstaller**

```bash
.venv/bin/pip install "../.."
.venv/bin/pip install pyinstaller==6.22.3
```

**5. Build with PyInstaller**

```bash
.venv/bin/pyinstaller "Session_Sniffer.spec"
```

**6. Retrieve the output and grant permissions**

The compiled executable will be located at (`.github/workflows/dist/Session_Sniffer` from the repository root):

```
dist/Session_Sniffer
```

Grant capture permissions to the standalone binary:

```bash
sudo setcap cap_net_raw,cap_net_admin,cap_sys_ptrace=eip dist/Session_Sniffer
```

Launch the compiled application:

```bash
./dist/Session_Sniffer
```

---

### 🍎 macOS (ARM64)

**1. Install system prerequisites**

macOS 14+ (ARM64 / Apple Silicon) includes `libpcap` by default. Ensure Python 3.14 is installed.

**2. Navigate to the workflows directory**

The PyInstaller spec file and the build virtual environment live here:

```bash
cd .github/workflows
```

**3. Create a virtual environment**

```bash
python3 -m venv --upgrade-deps .venv
```

**4. Install project dependencies and PyInstaller**

```bash
.venv/bin/pip install "../.."
.venv/bin/pip install pyinstaller==6.22.3
```

**5. Build with PyInstaller**

```bash
.venv/bin/pyinstaller "Session_Sniffer.spec"
```

**6. Retrieve the output and grant permissions**

The compiled executable will be located at (`.github/workflows/dist/Session_Sniffer_macOS` from the repository root):

```
dist/Session_Sniffer_macOS
```

Make the binary executable and grant capture permissions:

```bash
chmod +x dist/Session_Sniffer_macOS
sudo chmod 666 /dev/bpf*
```

Launch the compiled application:

```bash
./dist/Session_Sniffer_macOS
```

---

