Version 7 of the Stripe PHP library contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v7.

#### Table of Contents  
- [Breaking changes](#breaking-changes)
  - [Old PHP versions](#old-php-versions)
  - [Removed classes](#removed-classes)
  - [Removed methods](#removed-methods)

## Breaking changes

### Old Ruby versions

The library no longer supports PHP 5.4 and 5.5. The minimum required version is now PHP 5.6.

### Removed classes

| Removed class | Replacement class | Notes |
|---|---|---|
| `FileUpload` | [`File`](https://stripe.com/docs/api/files/create?lang=php) | - |
| `IssuerFraudWarning` | [`Radar\EarlyFraudWarning`](https://stripe.com/docs/api/early_fraud_warnings/retrieve?lang=php) | - | 

### Removed methods

| Removed method | Replacement method | Notes |
|---|---|---|
| `*.__toArray()` | `*.toArray()` | The method no longer takes any parameters, it will always convert recursively |
| `*.__toJson()` | `*.toJson()` | - |
| `ApplicationFee.refund()` | [`ApplicationFee::createRefund()`](https://stripe.com/docs/api/fee_refunds/create?lang=php) | - |
| `Charge.close_dispute()` | [`Dispute::close()`](https://stripe.com/docs/api/disputes/close?lang=php) | ID:  [`$charge->dispute`](https://stripe.com/docs/api/charges/object?lang=php#charge_object-dispute) |
| `Charge.markAsFraudulent()` | [`Charge::update()`](https://stripe.com/docs/api/charges/update?lang=php) | Parameters: `["fraud_details" => ["user_report" => "fraudulent"]]` |
| `Charge.markAsSafe()` | [`Charge::update()`](https://stripe.com/docs/api/charges/update?lang=php) | Parameters: `["fraud_details" => ["user_report" => "safe"]]` |
| `Charge.refund()` | [`Refund::create()`](https://stripe.com/docs/api/refunds/create?lang=php) | - |
| `Charge.updateDispute()` | [`Dispute.update()`](https://stripe.com/docs/api/disputes/update?lang=php) | ID:  [`$charge->dispute`](https://stripe.com/docs/api/charges/object?lang=php#charge_object-dispute) |
| `Customer.addInvoiceItem()` | [`InvoiceItem::create()`](https://stripe.com/docs/api/invoiceitems/create?lang=php) | Parameters: `["customer": $customer->id, ...]` |
| `Customer.cancelSubscription()` | [`Subscription::cancel()`](https://stripe.com/docs/api/subscriptions/cancel?lang=php) | ID: [`$customer->subscriptions->data[0]->id`](https://stripe.com/docs/api/customers/object?lang=php#customer_object-subscriptions-data) |
| `Customer.charges()` | [`Charge::all()`](https://stripe.com/docs/api/charges/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.invoiceItems()` | [`InvoiceItem::all()`](https://stripe.com/docs/api/invoiceitems/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.invoices()` | [`Invoice::all()`](https://stripe.com/docs/api/invoices/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.updateSubscription()` | [`Subscription::update()`](https://stripe.com/docs/api/subscriptions/update?lang=php) | ID: [`$customer->subscriptions->data[0]->id`](https://stripe.com/docs/api/customers/object?lang=php#customer_object-subscriptions-data) |
| `Recipient.transfers()` | [`Transfer::all()`](https://stripe.com/docs/api/transfers/list?lang=php) | Parameters: `["recipient" => $recipient->id, ...]` |
| `Source.delete()` | [`Source.detach()`](https://stripe.com/docs/api/sources/detach?lang=php) | - |
| `Transfer.reverse()` | [`Transfer::createReversal()`](https://stripe.com/docs/api/transfer_reversals/create?lang=php) | - |
| `UsageRecord::create()` | [`SubscriptionItem::createUsageRecord()`](https://stripe.com/docs/api/usage_records/create?lang=php) | - |
