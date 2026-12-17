---
name: windows-controls
description: "Help with Windows system controls — keyboard shortcuts, Settings paths, Control Center equivalents, window management, screenshots, launching apps, volume/brightness/Wi-Fi/Bluetooth/Focus, and automation via PowerShell, Task Scheduler, and registry. Use when the user asks about Windows shortcuts, how to open or control a Windows app, change system settings, assign hotkeys, or write PowerShell/cmd to drive the UI. Targets Windows 11. The agent cannot execute these commands on the user's PC."
type: workflow
lifecycle: active
---

# Windows Controls

Give exact, current-Windows 11 steps. Prefer Settings paths and copy-pasteable PowerShell or cmd. Do not invent menu names.

Default target is Windows 11 (23H2 / 24H2). Call out differences for Windows 10 when paths diverge.

## When answering

1. Lead with the fastest method (shortcut, then Settings path, then script).
2. Quote menu items exactly.
3. For automation, prefer PowerShell or Task Scheduler over brittle UI automation (SendKeys, AutoHotkey only if asked).
4. Warn about UAC, execution policy, and Accessibility/UI Automation permissions when scripts control other apps.
5. Never claim a registry or policy change is safe without noting it can require reboot or break after updates.
6. Never claim you opened, clicked, or typed on the user's PC. Skills only supply commands the user runs locally. Sandbox PowerShell/cmd does not reach their machine.
7. If the user wants remote drive of their Windows, give local scripts or suggest tools they own (SSH, WinRM, Tailscale). Do not execute raw commands from the network.

## Settings paths (Windows 11)

Open Settings with Win + I, or search from Start.

- Keyboard shortcuts — Settings → Accessibility → Keyboard
- App-specific hotkeys — usually inside the app or via PowerToys
- Virtual desktops — Win + Tab, or Settings → System → Multitasking
- Screenshots — Win + Shift + S (Snipping Tool)
- Search — Win + S or Settings → Privacy & security → Search
- Quick Settings (Control Center) — Win + A
- Focus / Do Not Disturb — Settings → System → Focus
- Display / Night light — Settings → System → Display
- Sound / Volume — Settings → System → Sound
- Wi-Fi — Settings → Network & internet → Wi-Fi
- Bluetooth — Settings → Bluetooth & devices
- Accessibility — Settings → Accessibility
- Startup apps — Settings → Apps → Startup
- Power & battery — Settings → System → Power

## Permission notes for scripts

Scripts that send keys or click UI need the process to run with appropriate rights. PowerShell execution policy may block scripts:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

UI Automation or SendKeys often requires the target app to be focused and the script to run in the user session.

## Automation stack

- PowerShell — first choice for most system tasks.
- Task Scheduler — for timed or event-based.
- PowerToys (Keyboard Manager, FancyZones) — for global hotkeys and window management.
- AutoHotkey — when asked for complex UI automation.
- Registry / Group Policy — last resort; document how to revert.

## Open an app (user must run this)

Do not pretend the agent launched it. Give the user one of these.

Start menu search or Win + R.

```powershell
Start-Process "Discord"
Start-Process "ms-settings:"
Start-Process "notepad"
```

```cmd
start "" "C:\Path\To\App.exe"
```

If it fails, the app is not in PATH or not installed. Check Start menu or `Get-StartApps`.

## Window and desktop management

- Task view / Virtual desktops — Win + Tab
- New virtual desktop — Win + Ctrl + D
- Switch desktops — Win + Ctrl + Left/Right
- Snap windows — Win + Arrow keys
- Full screen — F11 (apps) or Alt + Enter (some games)
- Cycle windows — Alt + Tab
- Cycle apps — Win + Tab or Alt + Esc

## Screenshots and recording

- Snipping Tool overlay — Win + Shift + S
- Full screen to clipboard — Print Screen
- Active window to clipboard — Alt + Print Screen
- Xbox Game Bar record — Win + Alt + R
- Snipping Tool app — search "Snipping Tool"

## Quick Settings

Win + A opens Quick Settings for Wi-Fi, Bluetooth, brightness, volume, Focus, etc.

## Safety

- Do not disable UAC, Defender, or Secure Boot unless the user already knows the risk and asks explicitly.
- Do not provide hidden input-monitoring or persistence recipes.
- Remote control of someone else's PC is out of scope.
