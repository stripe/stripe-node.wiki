Stripe's Node.js bindings allow you to pass additional options in the form of an object after the required arguments to any given method.

So, the `stripe.charges.refund()` ([documentation](https://stripe.com/docs/api/node#refund_charge)) method, for example, has a single **required** argument: the `chargeId` (ID of the charge that you wish to refund). You would simply pass this as an argument:

```js
stripe.charges.refund(chargeId);
```

There are additional optional arguments though:

 * amount
 * refund_application_fee

These are passed as the second argument, as a single object:

```js
stripe.charges.refund(chargeId, {
  amount: 123,
  refund_application_fee: true
});
```

In the case of *all* arguments being optional, you would simply pass them all in via this object (as the first argument though), e.g. using the `stripe.events.list()` method ([documentation](https://stripe.com/docs/api/node#list_events)):

```js
stripe.events.list({
  limit: 20,
  starting_after: 40
});
```