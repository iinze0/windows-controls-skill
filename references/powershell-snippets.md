---
description: Common PowerShell one-liners for Windows system control
---

# PowerShell Snippets

## Volume (approximate)
```powershell
$wshell = New-Object -ComObject WScript.Shell
1..10 | ForEach-Object { $wshell.SendKeys([char]175) }  # volume up
```

## Open Settings pages
```powershell
Start-Process "ms-settings:sound"
Start-Process "ms-settings:network-wifi"
Start-Process "ms-settings:bluetooth"
Start-Process "ms-settings:display"
```

## List installed apps
```powershell
Get-StartApps | Sort-Object Name
```
