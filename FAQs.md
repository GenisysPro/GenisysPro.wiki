<!-- NOTE: When editing this page, please use HTML syntax as demonstrated below.
<details><summary><b>INSERT_TITLE_OF_QUESTION</b></summary>
details
<br>more details
</details>
-->
Here are the answers to some of the most commonly asked questions about Genisys.
<br>
<details><summary><b>How to enable Xbox Live authentication?</b></summary>
Genisys includes capability to enforce Xbox Live authentication. This is strongly recommended for public servers. Enforcing Xbox Live authentication allows getting rid of auth plugins, reduces hackers and allows more effective banning.
<br><br>To enable this feature, simply set `online-mode` to `true` in `server.properties`, and restart your server.
<br><br><b>NOTE: This feature requires the OpenSSL extension for PHP. If you don't have the OpenSSL extension, update packages for Android and Windows can be found at our [website](https://itxtech.org/download/PHP%20for%20Genisys/). Linux/Mac users not using Docker will need to recompile PHP with the OpenSSL extension to use this feature.</b>
</details>
<br>
<details><summary><b>I cannot connect to servers hosted on the same computer with Windows 10 Edition Beta. How can I fix this?</b></summary>
<br>This is due to certain network security restrictions which are in place on Windows apps. To fix this, do one of the following:
<br><h3>Method 1: PowerShell (credits to @robske110)</h3>
Open Windows PowerShell and run the following command:
<br><br>`CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"`
<br><br>When you next open the game, you should be able to connect to your local server. If not, try the second method.
<br><h3>Method 2: Modify your options.txt (credits to @timm1292)</h3>
1. Navigate to `%localappdata%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\minecraftpe`.
<br>2. Open the `options.txt` in a text editor and find the option `dev_uselocalserver`. Set it to 1 and save the file.
<br>3. Restart your game and attempt to connect to your server.
</details>
<br>
<details><summary><b>What happened to /ms, /makeplugin, and the other developer commands?</b></summary>
These commands were considered unnecessary to be included in the server core. They have been moved to the [Genisys-DevTools](https://github.com/iTXTech/Genisys-DevTools) plugin. If you need these commands, please use this plugin instead.
<br>more details
</details>