# Migration guide for v24

This version of the SDK uses API version `2026-12-16.endive`. If the format of this API version looks new to you, see our new [API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process).

Please review our API changelog for [`2026-12-16.endive`](https://docs.stripe.com/changelog#2026-12-16.endive) to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The PHP SDK specific [changelog for v24](https://github.com/stripe/stripe-php/blob/master/CHANGELOG.md#24-0-0) has the corresponding changes in the SDKs as well as SDK specific breaking changes.

## SDK objects no longer expose API keys or webhook signing secrets

This change affects code that reads an API key or webhook signing secret from an SDK object by dumping, casting, or iterating over the object. It also affects code that serializes an event notification handler.

Starting in v24, the SDK stores API keys and webhook signing secrets in an opaque `Stripe\Util\Secret` object instead of plain properties. This changes what you see when you inspect an SDK object:

- `var_dump()`, `print_r()`, `var_export()`, `debug_zval_dump()`, and `(array)` casts show a redacted value. An API key keeps its prefix and last four characters, with asterisks in between, for example `sk_test_********************abcd`. A webhook signing secret shows as `whsec_...abcd`. Either shows `[redacted]` if the SDK doesn't recognize its format.
- `json_encode()`, `get_object_vars()`, and `foreach` over an object leave the key or secret out.

On PHP 8.2 and later, the SDK also marks the parameters that can carry an API key or secret with `#[\SensitiveParameter]`, so PHP hides their values from stack traces. The `$opts` and `$options` parameters of methods are marked, so a key passed as a string or inside an array such as `['api_key' => $apiKey]` no longer shows up in an exception's trace.

`Secret` is marked `@internal`, so don't use it directly in your code.

### Read API keys and webhook signing secrets from your own configuration

If your code reads an API key from an SDK object by casting, dumping, or iterating over it, use the value from the configuration you passed to the SDK instead. The same applies to webhook signing secrets.

```php
$options = \Stripe\Util\RequestOptions::parse(['api_key' => $apiKey]);

// Before: returned the key
$key = \get_object_vars($options)['apiKey'];

// After: the array has no apiKey entry. Use the value you passed in
$key = $apiKey;
```

### RequestOptions apiKey is no longer a declared property

On a `RequestOptions` instance, you can still read, set, and unset the key through `$options->apiKey`, and `isset($options->apiKey)` still works. Because the key is no longer a declared property, code that treats it as one behaves differently:

- `property_exists($options, 'apiKey')` returns false.
- `ReflectionProperty` throws a `ReflectionException`.
- Taking a reference to it (`$ref = &$options->apiKey`) raises an "Indirect modification of overloaded property" notice, and writes through the reference have no effect.

### Event notification handlers can't be serialized

Calling `serialize()` or `unserialize()` on a handler returned by `StripeClient::notificationHandler()` or `StripeClient::notificationHandlerWithoutVerification()` now throws a `LogicException`. Handlers can't be serialized because they contain the webhook signing secret and the client. A handler serialized with an earlier version can't be unserialized in v24 either. Build the handler in each request or worker process instead of caching it.

```php
$client = new \Stripe\StripeClient($apiKey);

// Before: this worked if the fallback callback was serializable, which a closure is not
$stored = \serialize($client->notificationHandler($webhookSecret, $fallbackCallback));

// After: build it where you use it
$handler = $client->notificationHandler($webhookSecret, $fallbackCallback);
```
