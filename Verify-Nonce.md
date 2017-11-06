To verify a nonce it is possible to use the `NonceVerification` class.

The class provide a single method with which is possible to verify nonces, admin referrer and ajax referrer.

```php
use Unprefix\Nonce\NonceValidation;

// Create the instance
$nonceVerify = new NonceVerification(
    new Nonce('nonce_action'),
    'name_action',
    'POST', // But can be GET, REQUEST
    false
);

$nonceVerify->verify();
```