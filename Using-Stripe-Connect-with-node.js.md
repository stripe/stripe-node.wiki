As of `2.1.0-rc2` stripe-node supports passing [Stripe Connect](https://stripe.com/docs/connect) access-tokens on a per request basis:

```js
stripe.RESOURCE.METHOD([params...][, ACCESS_TOKEN][, callback]);
```

For example:

```js
stripe.customers.update(
  yourCustomerId,
  { description: 'Updated description here' },
  accessToken, // Gained from the Connect OAuth POST
  function(err, updatedCustomer) {
    // ...
  }
);
```

**[Read more about integrating Connect OAuth flow](https://stripe.com/docs/connect/oauth)**.