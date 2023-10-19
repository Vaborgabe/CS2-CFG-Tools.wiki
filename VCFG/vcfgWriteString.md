`vcfgWriteString` iterates through objects and builds a string formatted and ready to be written as a VCFG file
# Syntax
```js
vcfgWriteString(obj, depth)
```
## Parameters
`obj`:
> The object to be converted to VCFG string

`depth`:
> Typically 0, this value increases indentation and is mostly used for recursion
# Example
```js
const cs2 = require('cs2-cfg-tools');

let vcfgObj = {
    config: {
        bindings: {
            '0': 'slot10'
        }
    }
};

let vcfgString = cs2.vcfgWriteString(vcfgObj, 0);

console.log(vcfgString);
```

Expected output
```
"config"
{
	"bindings"
	{
		"0"		"slot10"
	}
}
```
# See Also
* [readVCFG](https://github.com/Vaborgabe/CS2-CFG-Tools/wiki/readVCFG)
* [writeVCFG](https://github.com/Vaborgabe/CS2-CFG-Tools/wiki/writeVCFG)