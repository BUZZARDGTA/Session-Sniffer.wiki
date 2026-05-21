# 🐍 Running from Source (using a virtual environment)

Use this method if you want to run the application directly from the Python source code.

## Prerequisites

See the [Requirements](https://github.com/BUZZARDGTA/Session-Sniffer#%EF%B8%8F-requirements) section in the README.

## Steps

**1. Clone the repository**

```bat
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**2. Create a virtual environment**

```bat
python -m venv --upgrade-deps .venv
```

**3. Install the project and its dependencies**

```bat
.venv\Scripts\pip install -e .
```

**4. Run the application**

```bat
.venv\Scripts\python src\session_sniffer\main.py
```

---

# 🔨 Building Manually (PyInstaller)

Use this method to produce a standalone `Session_Sniffer.exe` from the source code, replicating the official CI build.

## Prerequisites

See the [Requirements](https://github.com/BUZZARDGTA/Session-Sniffer#%EF%B8%8F-requirements) section in the README.

## Steps

**1. Clone the repository** *(skip if already done)*

```bat
git clone https://github.com/BUZZARDGTA/Session-Sniffer.git
cd Session-Sniffer
```

**2. Navigate to the workflows directory**

The PyInstaller spec file and the build virtual environment live here.

```bat
cd .github\workflows
```

**3. Create a virtual environment**

```bat
python -m venv --upgrade-deps venv
```

**4. Install the project dependencies and PyInstaller**

```bat
venv\Scripts\pip install "..\.."
venv\Scripts\pip install pyinstaller
```

**5. Build with PyInstaller**

```bat
venv\Scripts\pyinstaller "session_sniffer.spec"
```

**6. Retrieve the output**

The compiled executable will be located at:

```
.github\workflows\dist\Session_Sniffer.exe
```

---
