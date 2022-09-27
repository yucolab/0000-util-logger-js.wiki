# overview

a logger written in nodejs, a wrapper based on winston and related plugins.

- a simple wrapper on winston and plugins to log with different transports ; 
- also published on npm with the same name ; 
- compatible with both cjs and esm syntax ; 


# example usages

## cjs

```
"use strict";

const logger = require("0000-util-logger-js");
const config = require("./config-logger.js");
const msg = "log info here, done via published npm package";

logger.init( config.config_obj );
logger.all.info( msg );
```

## esm

```
"use strict";

import {util_logger} from '0000-util-logger-js';
import {config_obj} from './config-logger.js';
const msg = "log msg via remote npm package in esm";

util_logger.init( config_obj );
util_logger.all.info( msg );
```

# usage notes
- the logger expects config object to be provided, and can be found inside the `test/` folder ; 
- local / npm test via both cjs and esm have all been grouped under the `test/` folder ; 
- the `config-logger.js` carries certain assumptions and requirements supposed to be met for [ all util loggers in the collection ](https://github.com/yucolab/0000-util-logger/wiki).  more info can be found in the wiki page of the repo which act as the index for all loggers.

# npm page
https://www.npmjs.com/package/@yucolab/0000-util-logger-js


# the collection / related repos
there are other yucolab loggers written in other languages, and they can be found [ via the index here ](https://github.com/yucolab/0000-util-logger/wiki).