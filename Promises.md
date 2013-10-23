Alongside the [version 2 release](https://github.com/stripe/stripe-node/wiki/Version-2) we added support for [promises](http://en.wikipedia.org/wiki/Promise_(programming)). Every resource method now returns a `Promises/A+` compliant promise in addition to supporting the conventional callback:

Using a regular callback:

```js
stripe.customers.create({...}, function(err, customer) {...});
```

Using a promise:

```js
stripe.customers.create({...})
  .then(function(customer){...}, function(err) {...});
```





