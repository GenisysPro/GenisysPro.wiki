Genisys added some special features, so if you want to only allow your plugin to be loaded by Genisys, you can something like this to your plugin:<br>
Genisys加入了许多特有的功能，所以如果你只想让你的插件适用于Genisys，你可以在插件中添加下列代码。<br>
```PHP
if($this->getServer()->getName() !== "Genisys"){
	$this->getLogger()->warning("This plugin requires certain features only provided by Genisys and may not function correctly on other PocketMine variants.");
	$this->getLogger()->info("You can get Genisys at https://github.com/iTXTech/Genisys");
	$this->setEnabled(false);
}
```
<br>
How to check iTX API Version<br>
如何检查是否运行了可用的iTX API<br>
```PHP
const iTXAPIVersion = "1.5.8"
if($this->getServer()->getiTXAPIVersion() !== self::iTXAPIVersion){
	$this->getLogger()->warning("The iTX API provided by this version of Genisys does not match this plugin's requirement. This plugin requires iTX API version {self::iTXAPIVersion}.");
	$this->getLogger()->info("You can get the latest version at https://ci.itxtech.org/");
	$this->setEnabled(false);
}
```
<br>
(Thanks for [RandomAltThingy's work](https://gist.github.com/RandomAltThingy/dc23b76a0f656a93dc28))
