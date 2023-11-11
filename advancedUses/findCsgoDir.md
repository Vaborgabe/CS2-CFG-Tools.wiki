# Finding CSGO's path using Registry keys and cfg-tools
## External Requirements
* A way to read registry keys, for this I will be using the node module [winreg](https://www.npmjs.com/package/winreg)
## Install and add requirements
```
npm i winreg
```
```js
const Registry = require('winreg');
const cs2 = require('cs2-cfg-tools');
```
## add registries and variables
```js
//Registry with main steam path
const steamRegKey = new Registry({
    hive: Registry.HKCU,
    key: '\\Software\\Valve\\Steam'
});

//Registry with active steam user's ID
const steamActiveUser = new Registry({
    hive: Registry.HKCU,
    key: '\\Software\\Valve\\Steam\\ActiveProcess'
});

//variables that will be used later on
let steamPath;
let libraryfolders;
let csPath;
let steamId;
```
## Traversing registry for important info
```js
//traverses for steam path
steamRegKey.values((err, items) => {
    if (err) {
	    //logs any error
        console.log('error', err);
    } else {
	    //traverses through all keys in the registry
        items.forEach(item => {
	        //finds SteamPath key
            if(item.name === 'SteamPath') {
	            //sets steamPath to value
                steamPath = item.value;
            }
        });
    }
});

//traverses for steam user id
steamActiveUser.values((err, items) => {
    if (err) {
	    //logs any error
        console.log('error', err);
    } else {
	    //traverses key
        items.forEach(item => {
	        //finds ActiveUser key
            if(item.name === 'ActiveUser') {
	            //value is stored in hex so converts to int
                steamId = parseInt(item.value);
            }
        });
    }
});
```
## Find where CS:GO (or any other steam game) is saved
All of the steam library folders are stored in a VDF file (which from my understanding is functionally the same as VCFG files)

Add this code right after the steam path is set in the steamRegKey traversal
```js
//sets steamPath to value
steamPath = item.value;
//Read libraryfolders.vdf
libraryfolders = cs2.readVCFGSync(steamPath + '/config/libraryfolders.vdf');
//iterate through all library folders
for(let key in libraryfolders) {
	//check iff app id (in this case 730 for CSGO) is in apps list
	if('730' in libraryfolders[key].apps) {
		//sets the cs path to the path of this library folder (replacing duplicate escape characters) and adds the path to csgo
		csPath = libraryfolders[key].path.replaceAll('\\\\', '\\') + '\\steamapps\\common\\Counter-Strike Global Offensive'
	}
}
```