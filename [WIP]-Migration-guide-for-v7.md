Version 7 of the Stripe PHP library contains a large number of changes. This guide will help you update your Stripe integration so that it keeps working as expected after you upgrade to v7.

#### Table of Contents  
- [Breaking changes](#breaking-changes)
  - [Old PHP versions](#old-php-versions)
  - [Removed classes](#removed-classes)
  - [Removed methods](#removed-methods)
  - [Changes to exceptions](#changes-to-exceptions)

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
| `Customer.addInvoiceItem()` | [`InvoiceItem::create()`](https://stripe.com/docs/api/invoiceitems/create?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.cancelSubscription()` | [`Subscription::cancel()`](https://stripe.com/docs/api/subscriptions/cancel?lang=php) | ID: [`$customer->subscriptions->data[0]->id`](https://stripe.com/docs/api/customers/object?lang=php#customer_object-subscriptions-data) |
| `Customer.charges()` | [`Charge::all()`](https://stripe.com/docs/api/charges/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.invoiceItems()` | [`InvoiceItem::all()`](https://stripe.com/docs/api/invoiceitems/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.invoices()` | [`Invoice::all()`](https://stripe.com/docs/api/invoices/list?lang=php) | Parameters: `["customer" => $customer->id, ...]` |
| `Customer.updateSubscription()` | [`Subscription::update()`](https://stripe.com/docs/api/subscriptions/update?lang=php) | ID: [`$customer->subscriptions->data[0]->id`](https://stripe.com/docs/api/customers/object?lang=php#customer_object-subscriptions-data) |
| `Recipient.transfers()` | [`Transfer::all()`](https://stripe.com/docs/api/transfers/list?lang=php) | Parameters: `["recipient" => $recipient->id, ...]` |
| `Source.delete()` | [`Source.detach()`](https://stripe.com/docs/api/sources/detach?lang=php) | - |
| `Transfer.reverse()` | [`Transfer::createReversal()`](https://stripe.com/docs/api/transfer_reversals/create?lang=php) | - |
| `UsageRecord::create()` | [`SubscriptionItem::createUsageRecord()`](https://stripe.com/docs/api/usage_records/create?lang=php) | - |

### Changes to exceptions

All exception classes have been renamed:

| Old name | New name | Notes |
|---|---|---|
| `Error\Api` | `Exception\UnknownApiErrorException` | - |
| `Error\ApiConnection` | `Exception\ApiConnectionException` | - |
| `Error\Authentication` | `Exception\AuthenticationException` | - |
| `Error\Base` | `Exception\ApiErrorException` | (see below) |
| `Error\Card` | `Exception\CardException` | - |
| `Error\Idempotency` | `Exception\IdempotencyException` | - |
| `Error\InvalidRequest` | `Exception\InvalidRequestException` | - |
| `Error\Permission` | `Exception\PermissionException` | - |
| `Error\RateLimit` | `Exception\RateLimitException` | - |
| `Error\SignatureVerification` | `Exception\SignatureVerificationException` | (see below) |
| `Error\OAuth\InvalidClient` | `Exception\OAuth\InvalidClientException` | - |
| `Error\OAuth\InvalidGrant` | `Exception\OAuth\InvalidGrantException` | - |
| `Error\OAuth\InvalidRequest` | `Exception\OAuth\InvalidRequestException` | - |
| `Error\OAuth\InvalidScope` | `Exception\OAuth\InvalidScopeException` | - |
| `Error\OAuth\OAuthBase` | `Exception\OAuth\OAuthErrorException` | (see below) |
| `Error\OAuth\UnsupportedGrantType` | `Exception\OAuth\UnsupportedGrantTypeException` | - |
| `Error\OAuth\UnsupportedResponseType` | `Exception\OAuth\UnsupportedResponseTypeException` | - |

Other notable changes:
- all exceptions thrown by the Stripe PHP library now implement the `Exception\ExceptionInterface` interface
- the exception classes no longer override the default exception constructor method. If you want to construct exceptions manually (for test purposes), you can use the `::factory()` static methods.
- `Exception\SignatureVerificationException` no longer derives from `Exception\ApiErrorException`
- the `OAuthBase.getErrorCode()` method is renamed to `OAuthErrorException.getStripeCode()`
