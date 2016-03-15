Genisys added some special features, so if you want to only allow your plugin to be loaded by Genisys,you can write something like this<br />
Genisys加入了许多特有的功能，所以如果你只想让你的插件适用于Genisys，你可以在插件中添加下列代码。<br />
```PHP
if(!$this->getServer()->getName()=="Genisys")
{ $this->getLogger()->warn("Sorry, this plugin is for Genisys, a software based off PocketMine.");
$this->getLogger()->info("Download it at https://github.com/itxtech/genisys");
$this->setEnabled(false);
}
```
<br />
(Thanks for [RandomAltThingy's work](https://gist.github.com/RandomAltThingy/dc23b76a0f656a93dc28))
