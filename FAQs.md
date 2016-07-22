Here are the answers to some of the most commonly asked questions about Genisys.

## I cannot connect to servers hosted on the same computer with Windows 10 Edition Beta. How can I fix this?

This is due to certain network security restrictions which are in place on Windows apps. To fix this, open Windows PowerShell and run the following command:

`CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"`

When you next open the game, you should be able to connect to your local server.