# DRAFT (v13 is not yet released)
# Changes in 13.0.0 - 2023-8-16
"⚠️" symbol highlights breaking changes.
This release includes breaking changes resulting from moving to use the new API version "2023-08-16". To learn more about these changes to Stripe products, see https://stripe.com/docs/upgrades#2023-08-16

### ⚠️ Changed
* Change the default behavior to perform 1 reattempt on retryable request failures (previously the default was 0). (https://github.com/stripe/stripe-node/pull/1803)
* Allow request-level options to disable retries. Previously, there was [a bug](https://github.com/stripe/stripe-node/commit/c17a9b65fd3dd9d9ea24eebbaa57f9e7c0a609cb) where passing `maxNetworkRetries: 0` to per-request options would still cause the request to fall back to using the `maxNetworkRetries` value specified on the client. The client value happened to be `0` by default before, but this bug might occur if you set the client option to a non-zero value, then passed `maxNetworkRetries: 0` as a per-request option somewhere. (https://github.com/stripe/stripe-node/pull/1808)

### ⚠️ Removed
* Remove deprecated `del` method on `Subcriptions`. Please use the `cancel` method instead, which was introduced in [v9.14.0](https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#9140---2022-07-18):
```typescript
// Before
stripe.subscriptions.del('sub_123);

// After
stripe.subscriptions.cancel('sub_123');
```
