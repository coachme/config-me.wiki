If you are looking for the config-me 0.1.0 module that was published by Radu Brehar, it's no longer available, but it was only a very simple wrapper around the [set-deep](https://www.npmjs.com/package/set-deep) module, so it's very easy to retrieve any lost functionality.

The code that was previously published under the `config-me` name with version 0.1.0 is reproduced here in case anyone needs it:

```js
'use strict'

var getDeep = require('set-deep').get
var CFG = {}

function set(config){
    CFG = config
}

set.get = function(name){
    return getDeep(name, CFG)
}

module.exports = set
```
