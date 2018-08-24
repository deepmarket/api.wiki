Here's a high level overview of how to add test cases to the project.

* First, you should probably have a look through some of [mocha](https://mochajs.org/#getting-started) and [chai's](http://www.chaijs.com/api/bdd/) docs.

* You may find it beneficial to cross-reference their docs with [our](https://github.com/shared-systems/api/tree/develop/test) code base to get a feel for how to write a test.

* Once you're comfortable with understanding how you might go about using them, make sure you have at least the minimum required [dependencies](https://github.com/shared-systems/api/blob/4ef102a877dff4994f7bfd5bb5ecaf9698727425/package.json#L20) (specified under `devDependencies` in `package.json` for developing with them.



``` javascript
"use strict";

let chai = require('chai');
let chai_http = require('chai-http');
let expect = chai.expect;

let utils = require('./utils');
let server = require('../app').server;
let customer = require('../api/models/customer_model');

chai.should();
chai.use(chai_http);

process.env.API_TEST = true;
```