# Windows Setup & Update Guide

> Requirements: **Python 3.12** and **Git**.

---

## 1) Install prerequisites

* **Python 3.12**
  Download from [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
  During install, **check “Add Python to PATH.”**

* **Git**
  Check first:

  ```powershell
  git --version
  ```

  If not installed, get it here: [https://git-scm.com/install/windows](https://git-scm.com/install/windows)

---

## 2) Choose a good folder

Pick a writable folder you control, e.g.:

```
C:\Users\YOURNAME\Code\
```

Avoid protected locations (e.g., `C:\Program Files\`), and avoid syncing/roaming folders if your IT policy is strict.

Create and enter the folder in **PowerShell**:

```powershell
mkdir C:\Users\YOURNAME\Code
cd C:\Users\YOURNAME\Code
```

---

## 3) Clone the repository

```powershell
git clone https://github.com/setiastro/setiastrosuitepro.git
cd setiastrosuitepro
```

> Tip: The remote named **origin** is set automatically to the URL above.

---

## 4) Create & activate a virtual environment

### Create the venv

```powershell
python -m venv .venv
```

### Activate (PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks scripts, either:

* Run PowerShell as Admin once: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
* Or use **Cmd** activation instead:

  ```cmd
  .\.venv\Scripts\activate.bat
  ```

### Deactivate (when you’re done)

```powershell
deactivate
```

---

## 5) Install dependencies

With the venv **activated**:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## 6) Run the app

Normal run:

```powershell
python setiastrosuitepro.py
```

Helpful troubleshooting run (extra logging & stack traces):

```powershell
python -X dev -X faulthandler setiastrosuitepro.py
```

> If your system maps Python 3.12 to `py -3.12`, you can replace `python` with `py -3.12` in the commands above.

---

## 7) Updating to the latest version

From inside the repo folder:

### Safe fast-forward update

```powershell
git fetch origin
git switch main        # or: git checkout main (older Git)
git pull --ff-only
```

### Force reset to the latest (discard local changes)

```powershell
git fetch origin
git switch main
git reset --hard origin/main
```

### If “origin” isn’t set (rare; only if you didn’t clone)

```powershell
git remote add origin https://github.com/setiastro/setiastrosuitepro.git
git fetch origin
```

Check remotes:

```powershell
git remote -v
```

---

## 8) One-click updater (recommended)

Create a file named **`update_saspro.cmd`** in the repo root (same folder as `setiastrosuitepro.py`) with the contents below:

```bat
@echo off
setlocal
cd /d "%~dp0"
git fetch origin
git switch main 2>nul || git checkout main
git pull --ff-only
echo.
echo ✅ Updated to latest on 'main'.
pause
```

Run `update_saspro.cmd` anytime to fetch & fast-forward to the newest version.

---

## 9) Typical workflow summary (copy & paste)

```powershell
# First time
git clone https://github.com/setiastro/setiastrosuitepro.git
cd setiastrosuitepro
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install onnx
python setiastrosuitepro.py
```

```powershell
# Later (new terminal session)
cd C:\Users\YOURNAME\Code\setiastrosuitepro
.\.venv\Scripts\Activate.ps1
python setiastrosuitepro.py
```

```powershell
# Update to latest
cd C:\Users\YOURNAME\Code\setiastrosuitepro
.\update_saspro.cmd
```

---

## 10) Troubleshooting quick notes

* **“python not found”** → Reopen terminal after install, or use `py -3.12`.
* **Activation script blocked** → Use `activate.bat` (Cmd) or adjust execution policy as noted.
* **Build errors** → Ensure `pip` is up to date; re-run installs in an activated venv.
* **Permission issues** → Move the repo to a user-writable path (see §2).


## 11) One-click Run SASpro (recommended)

Create a file named **`run_saspro.cmd`** in the repo root (same folder as `setiastrosuitepro.py`) with the contents below:

```bat
@echo off
setlocal
cd /d "%~dp0"

REM --- check venv ---
if not exist ".\.venv\Scripts\activate.bat" goto :no_venv

REM --- activate venv and run ---
call ".\.venv\Scripts\activate.bat"
echo Python being used:
python --version
where python
echo.

echo Running Seti Astro Suite Pro...
python setiastrosuitepro.py
set "rc=%ERRORLEVEL%"
echo.
echo Process exited with code %rc%.
echo.
pause
exit /b %rc%

:no_venv
echo [!] Missing virtual environment: ".venv"
echo     Create it in this folder and install deps, then re-run:
echo         python -m venv .venv
echo         .\.venv\Scripts\activate.bat
echo         python -m pip install --upgrade pip
echo         pip install -r requirements.txt
echo         pip install onnx
echo.
pause
exit /b 1
```

Run `run_saspro.cmd` anytime to run SASpro.
