Alongside the [version 2 release](https://github.com/stripe/stripe-node/wiki/Version-2) we added support for [promises](http://en.wikipedia.org/wiki/Promise_%28programming%29). Every resource method now returns a `Promises/A+` compliant promise in addition to supporting the conventional callback:

Using a regular callback:

```js
stripe.customers.create({...}, function(err, customer) {...});
```

Using a promise:

```js
stripe.customers.create({...})
  .then(function(customer){...}, function(err) {...});
```

Here's an example of creating a customer and then a new charge for that customer:

```js
stripe.customers.create({
  email: 'foo-customer@example.com'
}).then(function(customer) {
  return stripe.charges.create({
    amount: 1600,
    currency: 'usd',
    customer: customer.id
  });
}).then(function(charge) {
  // New charge created on a new customer
}, function(err) {
  // Deal with an error
});
```