## Automatic installation

[GenisysPro install script](https://github.com/GenisysPro/GenisysPro-Windows-Installer) is a Windows PowerShell script which makes installing GenisysPro on Windows very easy. It automatically downloads and installs required components to run GenisysPro.

## Manual installation

### Requirements
- [Microsoft Visual C++ Redistributable 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [PHP binary for Windows](https://github.com/GenisysPro/GenisysPro/files/1184876/PHP-7.0.21-WinNT-x64.zip)
- [GenisysPro PHAR file](https://genisyspro.github.io/GenisysPro/GenisysPro.phar)
- Start script for Windows: [`start.cmd`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.cmd) and/or [`start.ps1`](https://raw.githubusercontent.com/GenisysPro/GenisysPro/master/start.ps1) (click [here](https://github.com/GenisysPro/GenisysPro/wiki/Best-Practice-of-Running-GenisysPro-on-Windows#choose-a-suitable-start-script) for more information)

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