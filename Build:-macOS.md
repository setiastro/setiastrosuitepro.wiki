---

# Build: SetiAstroSuite Pro Install/Build instructions for macOS

The following has been tested/verified on:
macOS 26.0.1 (Apple silicon) and macOS 15.6.1 (Intel)

---

# Pre-Requisites.

## Install requisite package manager, python and pip packages (if needed)
1. [Homebrew](https://brew.sh)
- Homebrew is a macOS package manager that will be used to install required python version
- From Terminal window:
```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Close the terminal window and open a new one.

2. Python 3.12
- Python is installed using homebrew commands (installed to /opt/homebrew/bin/python3.12 Apple silicon or /usr/local/bin/python3.12 Intel)
```brew
brew install python@3.12
```

3. Install LLVM's OpenMP runtime library using Homebrew
```libomp
brew install libomp
```
---

## Option 1: Install SASPro using pip
This is one of the simplest methods for installing SASPro.  It is synchronized to the 'main' branch of the GitHub development repository.  You won't be able to play with bleeding-edge development version using this install method.

- From terminal window, create python venv:
```createvenv
python3.12 -m venv ~/setiasuite-venv && echo 'export NUMBA_THREADING_LAYER=omp' >> ~/setiasuite-venv/bin/activate && echo 'export DYLD_LIBRARY_PATH="$(brew --prefix libomp)/lib:${DYLD_LIBRARY_PATH}"' >> ~/setiasuite-venv/bin/activate
```
- Activate python venv
```
source ~/setiasuite-venv/bin/activate && pip install --upgrade pip
```
- Special command ***only required for Intel Mac running MacOS Tahoe 26.x***
```pipinstall_IntelMacOS26
python3.12 -m pip install --only-binary=:all: "llvmlite>=0.42,<0.43" "numba>=0.59"
```
- Install SASPro using pip
```pipinstallsaspro
pip install imagecodecs setiastrosuitepro
```

- To start SASPro from terminal window (requires that venv already exists):
```
source ~/setiasuite-venv/bin/activate && setiastrosuitepro
```

- To update from the terminal window using pip:
```
source ~/setiasuite-venv/bin/activate && pip install --upgrade setiastrosuitepro
```

### Creating a desktop shortcut to run SASPro installed with pip

1. In Terminal, copy/paste the following command as-is:
```shortcut
cat > ~/desktop/sas_run.command << 'EOF'
#!/bin/zsh
# Run the target script using a login zsh so your profile is loaded
# Replace the path if your home directory differs
/bin/zsh -l -c "source ~/setiasuite-venv/bin/activate && setiastrosuitepro"
# If you want Terminal to pause so you can read output, uncomment the following line:
# read -n 1 -s -p $'Press any key to close...\n'
EOF
```
2. Make the shortcut executable
```chmod
chmod +x ~/desktop/sas_run.command
```

### Creating a desktop shortcut to update SASPro using pip

1. In Terminal, copy/paste the following command as-is:
```shortcut
cat > ~/desktop/sas_update.command << 'EOF'
#!/bin/zsh
# Run the target script using a login zsh so your profile is loaded
# Replace the path if your home directory differs
/bin/zsh -l -c "source ~/setiasuite-venv/bin/activate && pip install --upgrade setiastrosuitepro"
# If you want Terminal to pause so you can read output, uncomment the following line:
# read -n 1 -s -p $'Press any key to close...\n'
EOF
```
2. Make the shortcut executable
```chmod
chmod +x ~/desktop/sas_update.command
```

---
## Option 2: Get the SAS Pro source from GitHub

1. Use git clone command to download SASPro source repository
- This only needs to be performed once.
```gitclone
cd ~
```
```
git clone https://github.com/setiastro/setiastrosuitepro.git
```
- For older versions of MacOS (like Sonoma 14.6.1) you may need to fully specify the git command path
```gitclonesonoma
cd ~
```
```
/usr/bin/git clone https://github.com/setiastro/setiastrosuitepro.git
```
2. Setup the python virtual environment
```venv
cd ~/setiastrosuitepro
python3.12 -m venv venv
```
2a. Append to end of activate script (only needs to be done once after creating venv)
```
echo 'export NUMBA_THREADING_LAYER=omp' >> venv/bin/activate
echo 'export DYLD_LIBRARY_PATH="$(brew --prefix libomp)/lib:${DYLD_LIBRARY_PATH}"' >> venv/bin/activate
```
3. Activate the python virtual environment
```activate
. venv/bin/activate
```
4. Install required dependencies using pip
```
./venv/bin/pip3 install -e .
```
5. Run SetiAstroSuite Pro from source
```
./venv/bin/python3 setiastrosuitepro.py
```
---

# Update script to "pull" new source changes from GitHub
The script has already been created and is included in the repository - update_saspro.sh
 
## Running the update script

1. In Terminal, cd into your setiastrosuitepro directory
```cd
cd ~/setiastrosuitepro
```
2. Execute the update_saspro.sh script - substitute main or dev for <branch>.
```update
./update_saspro.sh <branch> 
```

## Creating a desktop shortcut to update SASPro source

1. In Terminal, copy/paste the following command as-is:
```shortcut
cat > ~/desktop/sas_update.command << 'EOF'
#!/bin/zsh
# Run the target script using a login zsh so your profile is loaded
# Replace the path if your home directory differs
/bin/zsh -l -c "~/setiastrosuitepro/update_saspro.sh main"
# If you want Terminal to pause so you can read output, uncomment the following line:
# read -n 1 -s -p $'Press any key to close...\n'
EOF
```
2. Make the shortcut executable
```chmod
chmod +x ~/desktop/sas_update.command
```
---

# Simple script to run SASPro from source

---

## Create script (one time only)
1. In Terminal, cd into your setiastrosuitepro directory
```cd
cd ~/setiastrosuitepro
```
2. Create a script to run SASPro called run_saspro.sh
```create_run_saspro.sh
cat > run_saspro.sh << 'EOF'
#!/bin/zsh

# Get the directory where this script is located
SCRIPT_DIR="${0:A:h}"
ORIGINAL_DIR=$(pwd)

# Change to script directory
cd "$SCRIPT_DIR"

echo "📁 Working directory: $(pwd)"

# Check for virtual environment
if [[ ! -f "venv/bin/activate" ]]; then
    echo ""
    echo "❌ Missing virtual environment: \"venv\""
    echo "   Create it in this folder and install deps, then re-run:"
    echo "       python3.12 -m venv venv"
    echo "       source venv/bin/activate"
    echo "       ./venv/bin/pip3 install --upgrade pip"
    echo "       ./venv/bin/pip3 install -e ."
    echo ""
    read "?Press Enter to continue..."
    exit 1
fi

# Activate virtual environment
echo "🔧 Activating virtual environment..."
source "venv/bin/activate"

echo ""
echo "🐍 Python being used:"
venv/bin/python3 --version
which python3
echo ""

echo "🚀 Running SETI Astro Suite Pro..."
venv/bin/python3 setiastrosuitepro.py
RC=$?

echo ""
echo "🏁 Process exited with code $RC."
echo ""

# Deactivate virtual environment
deactivate 2>/dev/null || true

read "?Press Enter to continue..."

# Return to original directory
cd "$ORIGINAL_DIR"
exit $RC
EOF
```
3. Make the update.sh script executable
```make_executable
chmod +x run_saspro.sh
```
---

## Running the script

1. In Terminal, cd into your setiastrosuitepro directory
```cd
cd ~/setiastrosuitepro
```
2. Execute the run_saspro.sh script.
```run
./run_saspro.sh
```
## Creating a desktop shortcut to run SASPro from source

1. In Terminal, copy/paste the following command as-is:
```shortcut
cat > ~/desktop/sas_run.command << 'EOF'
#!/bin/zsh
# Run the target script using a login zsh so your profile is loaded
# Replace the path if your home directory differs
/bin/zsh -l -c "~/setiastrosuitepro/run_saspro.sh"
# If you want Terminal to pause so you can read output, uncomment the following line:
# read -n 1 -s -p $'Press any key to close...\n'
EOF
```
2. Make the shortcut executable
```chmod
chmod +x ~/desktop/sas_run.command
```

---

# Installing StarNet MacOS Apple Silicon (20-Oct-2025)

The following has been tested/verified on:
macOS 26.0.1 (Apple silicon)

---

## StarNet Download (this is specifically for Apple Silicon Macs)

This link will download the starnet zip archive - [StarNet2T](https://www.starnetastro.com/wp-content/uploads/2023/02/StarNet2T_MacOS.zip)
1. Extract and move the folder to a location out of the Downloads folder (Terminal command below copies to your home folder)
```copy
cp -r ~/Downloads/StarNet2T_MacOS ~
```

---

## StarNet2 Install libraries

2. Create the library folder and run install
```install
sudo mkdir /usr/local/lib
cd ~/StarNet2T_MacOS
sudo ./install.sh
```

---

## Connect SASPro to StarNet Executable

1. In SASPro Settings menu, select Preferences from pulldown
2. Click on the "Browse" button next to the "StarNet executable:" setting
3. Browse to the starnet2 executable found in your StarNet2T_MacOS folder and select it

---


## Increase Open File Limits (optional)
 - Not everyone needs to do this - only if you limitations to the number of open files during stacking
 - The default soft file open limit is 256.  If you think you might exceed this, perform the steps below
 - A reboot will be needed to apply the changes
 - Error reported from SAS Pro - "Failed to open images (memmap): [Errno 24] Too many open files."

 - Create limit.maxfiles.plist file
```create_plist
sudo tee /Library/LaunchDaemons/limit.maxfiles.plist > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple/DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
    <dict>
      <key>Label</key>
        <string>limit.maxfiles</string>
      <key>ProgramArguments</key>
        <array>
          <string>launchctl</string>
          <string>limit</string>
          <string>maxfiles</string>
          <string>8192</string>
          <string>81920</string>
        </array>
      <key>RunAtLoad</key>
        <true />
      <key>ServiceIPC</key>
        <false />
    </dict>
  </plist>
EOF
```
 - Type the following commands into terminal
```daemon_cmds
sudo chown root:wheel /Library/LaunchDaemons/limit.maxfiles.plist
sudo chmod 0644 /Library/LaunchDaemons/limit.maxfiles.plist
sudo launchctl load -w /Library/LaunchDaemons/limit.maxfiles.plist
```
 - Reboot your machine and test the file limits settings using commands below (8192 for soft limit and 81920 for hard limit)
```test
ulimit -Sn
ulimit -Hn
```
---