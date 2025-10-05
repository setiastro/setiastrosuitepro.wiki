---

# Build: SetiAstroSuite Pro Build instructions for macOS

The following has been tested/verified on macOS 26.0.1

---

## SAS-Pro Build instructions for macOS 26.0.1 (and newer) 04-Oct-2025

The following instructions are a guide to install the requsite packages to run SetiAstroSuite Pro from its Python source located on GitHub.

---

## Install requisite package manager and python package (if needed)
### 1) [Homebrew](https://brew.sh)
- Homebrew is a macOS package manager that will be used to install required python version
- From Terminal window:
```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Close the terminal window and open a new one.

### 2) Python 3.12
- Python is installed using homebrew commands (installed to /opt/homebrew/bin/python3.12)
```brew
brew install python@3.12
```

### 3) Setup alias
- From terminal window, edit your .zshrc file to add a command alias for python
- If the required python version changes in the future, the alias can be used to point the python command to the appropriate python verion
- Use the nano editor (or preferred terminal editor) to add the following line to your .zshrc file (by default this file doesn't exist so you will be creating it new)
- In terminal type command ```nano ~/.zshrc```
```.zshrc
alias python=/opt/homebrew/bin/python3.12
```

### 4) Apply alias (if needed)
 - Anytime a new terminal window is opened, the alias in .zshrc will be applied automatically
 - For the terminal window that was just used to create the .zshrc file, the alias can be applied using the following command
```source
source ~/.zshrc
```

### 5) Increase Open File Limits (optional)
 - The default soft file open limit is 256.  If you think you might exceed this, perform the step below
 - A reboot will be needed to apply the changes
 - Error reported from SAS Pro - "Failed to open images (memmap): [Errno 24] Too many open files."
```limits
 sudo bash -c 'echo "limit maxfiles 65536 200000" >> /etc/launchd.conf'
```

---

## Get the SAS Pro source from GitHub

---

### 1) Use git clone command to download SASPro source repository
- This only needs to be performed once.
```gitclone
cd ~
git clone https://github.com/setiastro/setiastrosuitepro.git
```
- Subsequent updates to the repository can be "pulled" using the following command
```gitpull
cd ~/setiastrosuitepro
git pull
```

### 2) Setup the python virtual environment
```venv
cd ~/setiastrosuitepro
python -m venv venv
. venv/bin/activate
```

### 3) Install required python packages using pip
```
pip install -r requirements.txt
```

### 4) Run SetiAstroSuite Pro from source
```
./venv/bin/python setiastrosuitepro.py
```


