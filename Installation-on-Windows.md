## Automatic installation

[GenisysPro install script](https://github.com/GenisysPro/GenisysPro-Windows-Installer) is a Windows PowerShell script which makes installing GenisysPro on Windows very easy. It automatically downloads and installs required components to run GenisysPro.

## Manual installation

### Requirements
- [Microsoft Visual C++ Redistributable 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [PHP binary for Windows](https://github.com/GenisysPro/GenisysPro/files/1184876/PHP-7.0.21-WinNT-x64.zip)
- [GenisysPro PHAR file](https://genisyspro.github.io/GenisysPro/GenisysPro.phar)
- Start script for Windows (see detailed information [below](#choose-a-suitable-start-script))

### Choose a suitable start script
GenisysPro provides two different start scripts for Windows: `start.ps1` and `start.cmd`.

[`start.ps1`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.ps1) is a Windows PowerShell Script. It supports running loop. However, it is only designed for the new Windows Console in Windows 10 and Windows Server 2016. On legacy console, this script floods the console with window title. Therefore, we only suggest use this script on Windows 10 and Windows Server 2016.

[`start.cmd`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.cmd) is a Windows Command Script. It does not support loop, but it works normally on all Windows versions without flooding the console.

You may choose to download both scripts. They will not interfere with each other.

### Setup
1. Install Microsoft Visual C++ Redistributable 2015. If you're unsure which download to choose, take the x86 package. If you have installed it on your computer, you can skip this step.
2. Make a new folder somewhere on your computer. This will be where you'll set your server up.
3. Extract the GenisysPro PHP binary package into the folder you created in step 2.
4. Copy the GenisysPro PHAR file into the folder you created in step 2.
5. Copy the start script you choose into the folder you created in step 2.

When you have finished the steps above, you should have a folder with the following contents:
- `bin` folder
- `GenisysPro.phar`
- `start.cmd` and/or `start.ps1`

Now, your server should be ready to run.

### Start your server
#### If you chose `start.cmd`
Open `start.cmd`, either from File Explorer or from Command Prompt.
#### If you chose `start.ps1`
##### With loop (server restarts after being stopped)
Run `.\start.ps1 -Loop` in Windows PowerShell console from the folder you store your GenisysPro files.
##### Without loop (server quits after being stopped)
Right-click on `start.ps1` in File Explorer, then select `Run with PowerShell`, or run `.\start.ps1 -Loop` in Windows PowerShell console from the folder you store your GenisysPro files.