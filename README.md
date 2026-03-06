# DSE-Patcher AutoLauncher

An automated version of [DSE-Patcher](https://github.com/ABdelrahmanAlaa1/DSE-Patcher) that silently handles the entire DSE (Driver Signature Enforcement) workflow in one double-click.

## ⚠️ Credits & Disclaimer

> **I am not a coder.** I did not write the original DSE-Patcher.
>
> - **All credit** for the original DSE-Patcher goes to **[ABdelrahmanAlaa1](https://github.com/ABdelrahmanAlaa1/DSE-Patcher)**
> - The modifications in this fork were made using **Claude Sonnet 4.6** (AI coding assistant)
> - I only described what I needed, and the AI made the code changes

## What This Does

Instead of the original GUI where you manually click "Disable DSE" → load your driver → click "Restore DSE", this version automates everything:

1. **Double-click the exe** → DSE is disabled silently
2. **Automatically launches** your configured program (e.g., `steamclient_loader_x64.exe`)
3. **Monitors** for a target process (e.g., `re9.exe`) to appear
4. **Restores DSE** automatically once the target process is detected
5. **Exits silently** — no windows, no interaction needed

## What Changed From Original

| Feature | Original DSE-Patcher | This Version |
|---------|---------------------|--------------|
| Interface | GUI with buttons | Silent/automated (no GUI) |
| DSE Disable | Manual button click | Automatic on launch |
| App Launch | Manual (you do it yourself) | Automatic (configurable) |
| DSE Restore | Manual button click | Automatic (watches for target process) |
| Configuration | None | INI file based |
| CLI Support | ❌ | ✅ (`-disable`, `-enable`, `-restore`) |

## Configuration

All settings are in `DSE-Patcher.ini` (auto-created on first run in the same folder as the exe):

```ini
[Settings]
; Program to launch after DSE is disabled
LaunchExe=steamclient_loader_x64.exe

; Process to watch for — once running, DSE will be restored
TargetProcess=re9.exe

; How often to check for the target process (milliseconds)
PollIntervalMs=1000

; Max wait time before restoring DSE anyway (seconds, 0 = wait forever)
TimeoutSeconds=120
```

**Change `TargetProcess`** to whatever exe your app spawns. It's fully dynamic — just edit the INI file.

## How to Use

1. Place `DSE-Patcher.exe` in the same folder as your loader (e.g., `steamclient_loader_x64.exe`)
2. Run `DSE-Patcher.exe` as **Administrator** (right-click → Run as administrator)
3. First run creates `DSE-Patcher.ini` — edit it if needed
4. Run again — everything happens silently

## CLI Mode (Advanced)

You can also use command-line flags:

```
DSE-Patcher.exe -disable    # Disable DSE only
DSE-Patcher.exe -enable     # Enable DSE only
DSE-Patcher.exe -restore    # Restore DSE to original value
DSE-Patcher.exe -help       # Show help
```

## Building From Source

### Prerequisites
- **Visual Studio 2022** with "Desktop development with C++" workload

### Steps
1. Open `DSE-Patcher.sln` in Visual Studio
2. Set configuration to **Release | x64** (dropdowns at the top)
3. Press **Ctrl + Shift + B** to build
4. Find the built exe at: `DSE-Patcher\x64\Release\DSE-Patcher.exe`

## Requirements

- Windows 8 or later (64-bit)
- Administrator privileges
- RTCore64 vulnerable driver (embedded in the exe)

## License

This project inherits the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html) from the original [DSE-Patcher](https://github.com/ABdelrahmanAlaa1/DSE-Patcher).
