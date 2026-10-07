# Windows Setup & Update Guide

> Requirements: **Python 3.12** and **Git**

Seti Astro Suite Pro now supports **direct pip installs** in addition to Git-based development installs.

---

## 🟢 Quick Start (Recommended for most users)

If you just want to **run SASpro** and don't plan to edit the code:

```powershell
python -m pip install --upgrade pip
pip install setiastrosuitepro
setiastrosuitepro
```

✔ No repo clone required
✔ Dependencies are installed automatically

---

## 🟠 One-click DEV Launcher (for testers who want the latest code without the command line)

If you want to **run the latest DEV code** but you don't want to touch the command line, use this single `.cmd` file. One double-click does everything:

* **First run:** checks for Python 3.12 and Git, clones the DEV branch, creates the virtual environment, installs SASpro, launches it.
* **Every run after:** fetches the latest DEV code, refreshes dependencies if they changed, launches SASpro.
* **Offline:** warns and launches the installed version instead of failing.

### How to use

1. Install **Python 3.12** from [[python.org](https://www.python.org/downloads/windows/)](https://www.python.org/downloads/windows/) — on the first install screen, check the box labelled **"Add Python to PATH"**.
2. Install **Git for Windows** from [[git-scm.com](https://git-scm.com/download/win)](https://git-scm.com/download/win) — defaults are fine.
3. Save the script below as **`SASpro_Launcher.cmd`** anywhere you like (Desktop works well — the `.cmd` can live anywhere, it doesn't have to sit next to the repo).
4. Double-click it.

The launcher installs SASpro to a fixed location: `C:\Users\YOURNAME\SetiAstro\setiastrosuitepro`. You can double-click the `.cmd` from Downloads, Desktop, or anywhere else — it always finds the same install.

> ⚠️ **Note:** The launcher does `git reset --hard origin/DEV` on every run, which **discards any local changes** inside the repo folder. That's deliberate — it keeps non-technical users from getting stuck with "I edited a file and now it won't update." If you want to tinker with the source, use the manual Git flow below instead.

### `SASpro_Launcher.cmd`

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion
title Seti Astro Suite Pro - Launcher

echo ============================================================
echo    Seti Astro Suite Pro  --  DEV branch launcher
echo ============================================================
echo.

REM =========================================================
REM  Configuration
REM =========================================================
set "REPO_URL=https://github.com/setiastro/setiastrosuitepro.git"
set "BRANCH=DEV"
set "INSTALL_ROOT=%USERPROFILE%\SetiAstro"
set "REPO_DIR=%INSTALL_ROOT%\setiastrosuitepro"
set "VENV=%REPO_DIR%\.venv"

REM =========================================================
REM  Locate Python 3.12 (prefer the py launcher, fall back to python)
REM =========================================================
set "PYTHON="
py -3.12 --version >nul 2>&1
if not errorlevel 1 (
    set "PYTHON=py -3.12"
) else (
    where python >nul 2>&1
    if not errorlevel 1 set "PYTHON=python"
)

if "%PYTHON%"=="" (
    echo [ERROR] Python 3.12 was not found on this computer.
    echo.
    echo    Please install Python 3.12 from:
    echo        https://www.python.org/downloads/windows/
    echo.
    echo    IMPORTANT: On the first install screen, check the box
    echo    labelled  "Add Python to PATH"  before clicking Install.
    echo.
    echo    After installing, double-click this file again.
    echo.
    pause
    exit /b 1
)

REM =========================================================
REM  Locate Git
REM =========================================================
where git >nul 2>&1
if errorlevel 1 (
    echo [ERROR] Git was not found on this computer.
    echo.
    echo    Please install Git for Windows from:
    echo        https://git-scm.com/download/win
    echo.
    echo    Accept the default install options, then double-click
    echo    this file again.
    echo.
    pause
    exit /b 1
)

REM =========================================================
REM  Make sure the install folder exists
REM =========================================================
if not exist "%INSTALL_ROOT%" mkdir "%INSTALL_ROOT%"

REM =========================================================
REM  Decide: first-time setup or update-and-run?
REM =========================================================
if exist "%REPO_DIR%\.git" goto :update_mode


REM ---------------------------------------------------------
REM  FIRST-TIME SETUP
REM ---------------------------------------------------------
:first_time_setup
echo [ Setup 1/3 ]  First-time setup detected.
echo               SASpro will be installed to:
echo                 %REPO_DIR%
echo.
echo [ Setup 2/3 ]  Downloading SASpro from the %BRANCH% branch...
echo.
git clone --branch %BRANCH% "%REPO_URL%" "%REPO_DIR%"
if errorlevel 1 (
    echo.
    echo [ERROR] Could not download the repository.
    echo         Please check your internet connection and try again.
    pause
    exit /b 1
)

cd /d "%REPO_DIR%"

echo.
echo [ Setup 3/3 ]  Building Python environment and installing SASpro.
echo               This can take several minutes on the first run.
echo               Please leave this window open until it finishes.
echo.

%PYTHON% -m venv ".venv"
if errorlevel 1 (
    echo [ERROR] Could not create the Python virtual environment.
    pause
    exit /b 1
)

call ".venv\Scripts\activate.bat"
python -m pip install --upgrade pip
pip install -e .
if errorlevel 1 (
    echo.
    echo [ERROR] Installation of SASpro failed.
    echo         The error message is above - please share it with support.
    pause
    exit /b 1
)
goto :run_app


REM ---------------------------------------------------------
REM  UPDATE AND RUN
REM ---------------------------------------------------------
:update_mode
echo [ Update 1/2 ]  Existing SASpro installation found at:
echo                 %REPO_DIR%
echo                 Fetching latest %BRANCH% from GitHub...
echo.
cd /d "%REPO_DIR%"
git fetch origin
if errorlevel 1 (
    echo [WARN]  Could not reach GitHub. Starting with the version you have.
    goto :activate_only
)
git switch %BRANCH% 2>nul || git checkout %BRANCH%
git reset --hard "origin/%BRANCH%"

echo.
echo [ Update 2/2 ]  Refreshing Python dependencies if needed...
echo.
if not exist "%VENV%\Scripts\activate.bat" (
    echo                 Virtual environment missing - rebuilding it...
    %PYTHON% -m venv ".venv"
    if errorlevel 1 (
        echo [ERROR] Could not create the Python virtual environment.
        pause
        exit /b 1
    )
    call ".venv\Scripts\activate.bat"
    python -m pip install --upgrade pip
    pip install -e .
) else (
    call ".venv\Scripts\activate.bat"
    pip install -e . --upgrade --quiet
)
goto :run_app


:activate_only
if not exist "%VENV%\Scripts\activate.bat" (
    echo [ERROR] No virtual environment found and no network to rebuild one.
    pause
    exit /b 1
)
call "%VENV%\Scripts\activate.bat"


REM ---------------------------------------------------------
REM  LAUNCH
REM ---------------------------------------------------------
:run_app
echo.
echo ============================================================
echo    Launching Seti Astro Suite Pro ...
echo ============================================================
echo.
setiastrosuitepro
set "rc=%ERRORLEVEL%"
if not "%rc%"=="0" (
    echo.
    echo [NOTE] SASpro exited with code %rc%.
    echo        If that was unexpected, please share the output above.
    pause
)
endlocal
exit /b %rc%
```

---

## 1) Install prerequisites

### Python 3.12

Download from
[https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

During install, **check "Add Python to PATH."**

### Git

Check first:

```powershell
git --version
```

If not installed, get it here:
[https://git-scm.com/install/windows](https://git-scm.com/install/windows)

---

## 2) Choose a good folder (Git users)

Pick a writable folder you control, e.g.:

```
C:\Users\YOURNAME\Code\
```

Avoid protected locations (e.g. `C:\Program Files\`) and syncing folders.

```powershell
mkdir C:\Users\YOURNAME\Code
cd C:\Users\YOURNAME\Code
```

---

## 3) Clone the repository (developers & testers)

```powershell
git clone https://github.com/setiastro/setiastrosuitepro.git
cd setiastrosuitepro
```

> The remote named **origin** is set automatically.

---

## 4) Create & activate a virtual environment (recommended)

```powershell
python -m venv .venv
```

### Activate (PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks scripts:

```cmd
.\.venv\Scripts\activate.bat
```

Deactivate when done:

```powershell
deactivate
```

---

## 5) Install SASpro (IMPORTANT – new step)

Because SASpro is now a proper Python package, **this step is required once after cloning**.

### Option A — Editable install (recommended)

```powershell
pip install -e .
```

✔ Required for contributors
✔ Code changes apply immediately

### Option B — Regular install (rare)

```powershell
pip install .
```

---

## 6) Run the app

### Normal run

```powershell
setiastrosuitepro
```

### Debug / troubleshooting run

```powershell
python -X dev -X faulthandler -m setiastro.saspro
```

---

## 7) Updating to the latest version (Git users)

### Safe fast-forward update

```powershell
git fetch origin
git switch main
git pull --ff-only
```

If dependencies changed:

```powershell
pip install -e . --upgrade
```

### Force reset to latest (discard local changes)

```powershell
git fetch origin
git switch main
git reset --hard origin/main
pip install -e . --upgrade
```

---

## 8) One-click updater (recommended)

Create a file named **`update_saspro.cmd`** in the repo root (same folder as `pyproject.toml`) with the contents below:

```bat
@echo off
setlocal
cd /d "%~dp0"

REM --- fetch + hard reset main to match origin (DISCARDS local changes) ---
git fetch origin
git switch main 2>nul || git checkout main
git reset --hard origin/main

REM --- OPTIONAL: remove untracked files/folders too (uncomment if desired) ---
REM git clean -fd

REM --- ensure venv exists ---
if not exist ".\.venv\Scripts\activate.bat" goto :no_venv

REM --- activate venv ---
call ".\.venv\Scripts\activate.bat"

REM --- upgrade pip + refresh editable install (pulls updated deps too) ---
python -m pip install --upgrade pip
pip install -e . --upgrade

echo.
echo ✅ Updated SASpro (code + Python package/dependencies) on 'main' (local changes discarded).
pause
exit /b 0

:no_venv
echo [!] Missing virtual environment: ".venv"
echo     Create it in this folder, then re-run:
echo         python -m venv .venv
echo         .\.venv\Scripts\activate.bat
echo         python -m pip install --upgrade pip
echo         pip install -e .
echo.
pause
exit /b 1
```

---

## 9) Typical workflow summary

### First-time developer setup

```powershell
git clone https://github.com/setiastro/setiastrosuitepro.git
cd setiastrosuitepro
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
setiastrosuitepro
```

### Later (new terminal session)

```powershell
cd C:\Users\YOURNAME\Code\setiastrosuitepro
.\.venv\Scripts\Activate.ps1
setiastrosuitepro
```

---

## 10) Troubleshooting quick notes

* **Module not found after clone** → You forgot:

  ```powershell
  pip install -e .
  ```

* **Wrong version running**

  ```powershell
  pip uninstall setiastrosuitepro -y
  pip install -e .
  ```

* **PyPI vs Git**

  * `pip install setiastrosuitepro` → released version
  * `pip install -e .` → your local Git checkout

---

## ⚠️ Versioning note (important)

* PyPI **does not allow overwriting versions**
* Once a version (e.g. `1.6.0`) exists, it cannot be replaced
* Development continues on Git until the next release

---

## 11) One-click Run SASpro (Git users)

Create **`run_saspro.cmd`** in the repo root:

```bat
@echo off
setlocal
cd /d "%~dp0"

if not exist ".\.venv\Scripts\activate.bat" goto :no_venv

call ".\.venv\Scripts\activate.bat"
python --version
echo.

echo Running Seti Astro Suite Pro...
python setiastrosuitepro.py
set "rc=%ERRORLEVEL%"
echo.
pause
exit /b %rc%

:no_venv
echo [!] Missing virtual environment ".venv"
pause
exit /b 1
```