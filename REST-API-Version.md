It is important for you to check what version of the Stripe REST API you're currently consuming ([via the dashboard](https://manage.stripe.com/account/apikeys)). You can explicitly set the version you wish to use like so:

```js
var stripe = require('stripe')('your api key');
stripe.setApiVersion('2013-08-13'); // latest as of 18th Oct 2013
```