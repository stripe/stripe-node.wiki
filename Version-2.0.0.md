On October 18th 2013 the `node-stripe` repo (originally created by [Ask Bjørn Hansen](Ask Bjørn Hansen)) was transferred to [github.com/stripe/stripe-node](http://github.com/stripe/stripe-node/), where it will continue to be officially maintained by Stripe.

Alongside this transfer, Stripe has released version 2.0.0 of the bindings, which includes the following new features:

 * Added various missing resources (disputes, cards, etc.)
 * Refactored the codebase: cleanliness and testability were the priorities
 * Added a test suite (integration and unit tests)
 * All resource methods now return promises (in addition to supporting callbacks)

### Incompatibilities with < 2.0.0

Version 2.0.0 is mostly compatible with earlier versions. One key difference is that `2.0.0` solely uses camel-case for resources and method names, so `stripe.customers.update_subscription`, for example, is now `stripe.customer.updateSubscription`.

