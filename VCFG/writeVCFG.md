`writeVCFG` and `writeVCFGSyncc` both convert and write objects to VCFG files, the only difference `writeVCFG` executes that code asynchronously and `writeVCFGSync` executes it synchronously
# writeVCFG
## Syntax
```js
writeVCFG(path, obj)
```
### Parameters
`path`:
> The path to the VCFG file to write to

`obj`:
> The object to be converted to VCFG
## Example
```js
const cs2 = require('cs2-cfg-tools');

const outPath = `./out\\cs2_user_keys.vcfg`;

let vcfgObj = {
    config: {
        bindings: {
            '0': 'slot10'
        }
    }
};

cs2.writeVCFG(outPath, vcfgObj);
```

out/cs2_user_keys.vcfg expected contents
```
"config"
{
	"bindings"
	{
		"0"		"slot10"
	}
}
```
# writeVCFGSync
## Syntax
```js
writeVCFG(path, obj)
```
### Parameters
`path`:
> The path to the VCFG file to write to

`obj`:
> The object to be converted to VCFG
## Example
```js
const cs2 = require('cs2-cfg-tools');

const outPath = `./out\\cs2_user_keys.vcfg`;

let vcfgObj = {
    config: {
        bindings: {
            '0': 'slot10'
        }
    }
};

cs2.writeVCFGSync(outPath, vcfgObj);
```

out/cs2_user_keys.vcfg expected contents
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
* [vcfgWriteString](https://github.com/Vaborgabe/CS2-CFG-Tools/wiki/vcfgWriteString)