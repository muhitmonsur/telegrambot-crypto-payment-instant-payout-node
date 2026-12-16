# Changelog

## 1.0.1 (2026-12-16)

### Security

- `verifyWebhook()` now checks the signature before it reads `status_code`. Before this fix, a request that carried only the public key, with no valid signature, was reported as a cancelled order (status `20000`), which let anyone who knew the public key trigger a cancellation in integrations that acted on that status.
- `verifyWebhook()` fails closed: it rejects every request with status `2030` while the public key or secret key is blank, so a callback signed with an empty HMAC key can never verify.
- The constructor now rejects blank or whitespace-only credentials, not just empty ones.
- The README and Express example now only act on orders that exist and were created with PayerURL, so a webhook cannot change orders placed with another payment method.

Thanks to Naoki Kawahigashi for reporting the related payment-callback issue (empty credentials accepted, and orders from other payment methods affected) in the PayerURL WooCommerce plugin, which prompted this review.

### Added

- A signed cancellation result now includes `payload`, so the order can be identified.

## 1.0.0

- Initial release.
