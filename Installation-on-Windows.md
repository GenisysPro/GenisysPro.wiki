## Automatic installation

[GenisysPro install script](https://github.com/GenisysPro/GenisysPro-Windows-Installer) is a Windows PowerShell script which makes installing GenisysPro on Windows very easy. It automatically downloads and installs required components to run GenisysPro.

## Manual installation

### Requirements:
- [Microsoft Visual C++ Redistributable 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [PHP binaries for Windows](https://storage.googleapis.com/itx-technologies-141911.appspot.com/php_for_genisys%2Fphp_windows_x64_7.0.17.zip)
- [GenisysPro PHAR package](https://gitlab.com/GenisysPro/GenisysPro/builds/artifacts/master/download?job=phar)

### Setup
1. Install Microsoft Visual C++ 2015. If you're unsure which download to choose, take the x86 package.
2. Make a new folder somewhere on your computer. This will be where you'll set your server up.
3. Extract the GenisysPro PHP package into the folder you created in step 2. Make sure that the extracted `bin` folder is located in the same folder as your Genisys PHAR. If it is not, move it.
4. Copy `start.cmd` from your extracted PHP package to the same folder as your GenisysPro PHAR.

Once you have done all of the above, your server should be able to be run with the `start.cmd`.