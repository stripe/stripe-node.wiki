Version 7 of stripe's Node.js library contains some backwards incompatible changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v7.

## Breaking changes

### Node versions

The library no longer supports Node 4, 5, 7 or 9, all of which have reached end-of-life (EOL) and no longer receive security updates. 

Currently supported versions are: 6.0 or higher, 8.1 or higher, and 10.0 or higher. While we continue to support Node 6 due to its broad usage, note that it has also reached EOL and we encourage upgrading as soon as possible.

We recommend using Node v10.13.0 (LTS) or higher.

### Removed methods

The following table contains the list of deprecated methods which have been removed, as well as their replacement.

| Removed method | Replacement | Documentation |
|---|---|---|
| `applicationFees.refund(feeId, params)` | `applicationFees.createRefund(feeId, params)` | [Link](https://stripe.com/docs/api/fee_refunds/create?lang=node) |
| `balance.listTransactions()` | `balanceTransactions.list()` | [Link](https://stripe.com/docs/api/balance/balance_history?lang=node) |
| `balance.retrieveTransaction()` | `balanceTransactions.retrieve()` | [Link](https://stripe.com/docs/api/balance/balance_transaction_retrieve?lang=node) |
| `chargeRefunds.create()` | `refunds.create()` | [Link](https://stripe.com/docs/api/refunds/create?lang=node) |
| `chargeRefunds.retrieve()` | `refunds.retrieve()` | [Link](https://stripe.com/docs/api/refunds/retrieve?lang=node) |
| `chargeRefunds.update()` | `refunds.update()` | [Link](https://stripe.com/docs/api/refunds/update?lang=node) |
| `chargeRefunds.list()` | `refunds.list()` | [Link](https://stripe.com/docs/api/refunds/list?lang=node) |
| `charges.refund(chargeId)` | `refunds.create({charge: chargeId})` | [Link](https://stripe.com/docs/api/refunds/create?lang=node) |
| `charges.createRefund(chargeId)` | `refunds.create({charge: chargeId})` | [Link](https://stripe.com/docs/api/refunds/create?lang=node) |
| `charges.retrieveRefund(chargeId, refundId)` | `refunds.retrieve(refundId)` | [Link](https://stripe.com/docs/api/refunds/retrieve?lang=node) |
| `charges.updateRefund(chargeId, refundId, params)` | `refunds.update(refundId, params)` | [Link](https://stripe.com/docs/api/refunds/update?lang=node) |
| `charges.listRefunds(chargeId)` | `refunds.list({charge: chargeId})` | [Link](https://stripe.com/docs/api/refunds/list?lang=node) |
| `charges.updateDispute(chargeId, params)` | `disputes.update(disputeId, params)` | [Link](https://stripe.com/docs/api/disputes/update?lang=node) |
| `charges.closeDispute(chargeId)` | `disputes.close(disputeId)` | [Link](https://stripe.com/docs/api/disputes/close?lang=node) |
| `charges.markAsSafe(id)` | `charge.update(id, {fraud_details: {user_report: 'safe'}})` | [Link](https://stripe.com/docs/api/charges/update?lang=node#update_charge-fraud_details-user_report) |
| `charges.markAsFraudulent(id)` | `charge.update(id, {fraud_details: {user_report: 'fraudulent'}})` | [Link](https://stripe.com/docs/api/charges/update?lang=node#update_charge-fraud_details-user_report) |
| `customerCards.create()` | `customers.createSource()` | [Link](https://stripe.com/docs/api/cards/create?lang=node) |
| `customerCards.del()` | `customers.deleteSource()` | [Link](https://stripe.com/docs/api/cards/delete?lang=node) |
| `customerCards.list()` | `customers.listSources()` | [Link](https://stripe.com/docs/api/cards/list?lang=node) |
| `customerCards.retrieve()` | `customers.retrieveSource()` | [Link](https://stripe.com/docs/api/cards/retrieve?lang=node) |
| `customerCards.update()` | `customers.updateSource()` | [Link](https://stripe.com/docs/api/cards/update?lang=node) |
| `customers.createCard()` | `customers.createSource()` | [Link](https://stripe.com/docs/api/cards/create?lang=node) |
| `customers.retrieveCard()` | `customers.retrieveSource()` | [Link](https://stripe.com/docs/api/cards/retrieve?lang=node) |
| `customers.updateCard()` | `customers.updateSource()` | [Link](https://stripe.com/docs/api/cards/update?lang=node) |
| `customers.deleteCard()` | `customers.deleteSource()` | [Link](https://stripe.com/docs/api/cards/delete?lang=node) |
| `customers.listCards()` | `customers.listSources({object: 'card'})` | [Link](https://stripe.com/docs/api/cards/list?lang=node) |
| `customers.createSubscription()` | `subscriptions.create()` | [Link](https://stripe.com/docs/api/subscriptions/create?lang=node) |
| `customers.retrieveSubscription()` | `subscriptions.retrieve()` | [Link](https://stripe.com/docs/api/subscriptions/retrieve?lang=node) |
| `customers.updateSubscription()` | `subscriptions.update()` | [Link](https://stripe.com/docs/api/subscriptions/update?lang=node) |
| `customers.deleteSubscriptionDiscount()` | `subscriptions.deleteDiscount()` | [Link](https://stripe.com/docs/api/discounts/subscription_delete?lang=node) |
| `customers.listSubscriptions()` | `subscriptions.list()` | [Link](https://stripe.com/docs/api/subscriptions/list?lang=node) |
| `customers.cancelSubscription()` | `subscriptions.del()` | [Link](https://stripe.com/docs/api/subscriptions/cancel?lang=node) |
| `customerSubscriptions.create()` | `subscriptions.create()` | [Link](https://stripe.com/docs/api/subscriptions/create?lang=node) |
| `customerSubscriptions.retrieve()` | `subscriptions.retrieve()` | [Link](https://stripe.com/docs/api/subscriptions/retrieve?lang=node) |
| `customerSubscriptions.update()` | `subscriptions.update()` | [Link](https://stripe.com/docs/api/subscriptions/update?lang=node) |
| `customerSubscriptions.cancel()` | `subscriptions.del()` | [Link](https://stripe.com/docs/api/subscriptions/cancel?lang=node) |
| `customerSubscriptions.list()` | `subscriptions.list()` | [Link](https://stripe.com/docs/api/subscriptions/list?lang=node) |
| `fileUploads.create()` | `files.create()` | [Link](https://stripe.com/docs/api/files/create?lang=node) |
| `fileUploads.retrieve()` | `files.retrieve()` | [Link](https://stripe.com/docs/api/files/retrieve?lang=node) |
| `fileUploads.list()` | `files.list()` | [Link](https://stripe.com/docs/api/files/list?lang=node) |
| `invoices.retrieveLines()` | `invoices.listLineItems()` | [Link](https://stripe.com/docs/api/invoices/invoice_lines?lang=node) |
| `payouts.listTransactions()` | `balanceTransactions.list()` with `{'payout': <payout_id>}` | [Link](https://stripe.com/docs/api/balance/balance_history?lang=node#balance_history-payout) |
| `recipientCards.create()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipientCards.retrieve()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipientCards.update()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipientCards.del()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipientCards.list()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipients.createCard()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipients.retrieveCard()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipients.updateCard()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipients.deleteCard()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `recipients.listCards()` | None, use Connect instead | [Link](https://stripe.com/docs/connect) |
| `transfers.cancel(transferId)` | `payouts.cancel(payoutId)` | [Link](https://stripe.com/docs/api/payouts/cancel?lang=node) |
| `transfers.listTransactions(transferId)` | `balanceTransactions.list({payout: payoutId})` | [Link](https://stripe.com/docs/api/balance/balance_history?lang=node#balance_history-payout) |
| `transfers.reverse()` | `transfers.createReversal()` | [Link](https://stripe.com/docs/api/transfer_reversals/create?lang=node) |


#### `getMetadata()` and `setMetadata()`

The `getMetadata()` and `setMetadata()` methods have been removed on all resources. 

[Metadata](https://stripe.com/docs/api/metadata?lang=node) can be retrieved using the standard `retrieve()` and `list()` methods, and set using the standard `create()` and `update()` methods.

```js
// Before:
stripe.charges.setMetadata(charge.id, {foo: 'bar'});
// After:
stripe.charges.update(charge.id, {metadata: {foo: 'bar'}});

// Before:
stripe.charges.getMetadata(charge.id).then((metadata) => {
  console.log(metadata.foo);
});
// After:
stripe.charges.retrieve(charge.id).then((charge) => {
  console.log(charge.metadata.foo);
})
```

#### Nested resources

Previously, it was possible to access "nested" resources using this form:

```js
const transferReversals = new resources.TransferReversal(stripe, {transferId: 'tr_123'});
transferReversals.update('trr_123', params);
```

This is no longer possible. Nested resources must now be accessed via methods on their parent resources:

```js
stripe.transfers.updateReversal('tr_123', 'trr_123', params);
```

### Modified methods

- The `invoices.retrieveUpcoming()` method now accepts a single argument, an object with all the request parameters. Previously the customer ID and subscription ID could be passed as strings before the rest of the parameters.

  ```js
  // Before:
  invoices.retrieveUpcoming('sub_123', params);
  // After:
  invoices.retrieveUpcoming({subscription: 'sub_123', ...params});

  // Before:
  invoices.retrieveUpcoming('cus_123', params);
  // After:
  invoices.retrieveUpcoming({customer: 'cus_123', ...params});
  ```
