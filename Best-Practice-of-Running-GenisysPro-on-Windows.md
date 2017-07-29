## Choose a suitable start script
GenisysPro provides two different start scripts for Windows: `start.ps1` and `start.cmd`.

[`start.ps1`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.ps1) is a Windows PowerShell Script. It supports running loop. However, it is only designed for the new Windows Console in Windows 10 and Windows Server 2016. On legacy console, this script floods the console with window title. Therefore, we only suggest use this script on Windows 10 and Windows Server 2016.

[`start.cmd`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.cmd) is a Windows Command Script. It does not support loop, but it works normally on all Windows versions without flooding the console.

You may choose to download both scripts. They will not interfere with each other.

## Start your server with Windows PowerShell Script (`start.ps1`)
### With loop (server restarts after being stopped)
Run `.\start.ps1 -Loop` in Windows PowerShell console from the folder you store your GenisysPro files.
### Without loop (server quits after being stopped)
Right-click on `start.ps1` in File Explorer, then select `Run with PowerShell`, or run `.\start.ps1 -Loop` in Windows PowerShell console from the folder you store your GenisysPro files.