`readVCFG` and `readVCFGSync` both read and parse VCFG into objects, the only difference `readVCFG` executes that code asynchronously and `readVCFGSync` executes it synchronously
# readVCFG
## Syntax
```js
readVCFG(path, callback)
```
### Parameters
`path`:
> The path to the VCFG file to read

`callback`:
> A callback function or arrow function that's called upon completion, the parsed object will be sent to the callback
## Examples
### Using arrow functions
```js
const cs2 = require('cs2-cfg-tools');

//path to local cs2 user keybind VCFG file
const vcfgPath = `C:\\Program Files (x86)\\Steam\\userdata\\${STEAMUSERID}\\730\\remote\\cs2_user_keys.vcfg`;

cs2.readVCFG(vcfgPath, (data) => {;
    console.log(data);
});
```
### Using callback function
```js
const cs2 = require('cs2-cfg-tools');

//path to local cs2 user keybind VCFG file
const vcfgPath = `C:\\Program Files (x86)\\Steam\\userdata\\${STEAMUSERID}\\730\\remote\\cs2_user_keys.vcfg`;

function callback(data) {
    console.log(data);
}

cs2.readVCFG(vcfgPath, callback);
```
# readVCFGSync
## Syntax
```js
readVCFGSync(path)
```
### Parameters
`path`:
> The path to the VCFG file to read

### Return Value
A new object from the vcfg file data
## Examples
```js
const cs2 = require('cs2-cfg-tools');

//path to local cs2 user keybind VCFG file
const vcfgPath = `C:\\Program Files (x86)\\Steam\\userdata\\${STEAMUSERID}\\730\\remote\\cs2_user_keys.vcfg`;

let vcfgData = cs2.readVCFGSync(vcfgPath);

console.log(vcfgData);
```
# See Also
* [writeVCFG](https://github.com/Vaborgabe/CS2-CFG-Tools/wiki/writeVCFG)
* [vcfgWriteString](https://github.com/Vaborgabe/CS2-CFG-Tools/wiki/vcfgWriteString)