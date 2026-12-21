# PAYPERSONAUTH-CSRF-INVALID: Missing X-Pay-Channel or mismatched X-CSRF header

## Error DSL

```log-error-dsl
{"category":"SECURITY","causes":["Mutating channel request omitted X-Pay-Channel: 1 or supplied an expired or mismatched X-CSRF token."],"code":"PAYPERSONAUTH-CSRF-INVALID","doNot":["Do not weaken CSRF header enforcement or accept state-changing GET requests."],"meaning":"Channel API rejected a state-changing request with HTTP 403 due to missing or invalid CSRF headers.","owner":"service:pay-personauth-com","relatedEventTypes":["validation_failed","error_raised"],"remediation":["Reload the authenticated channel session page to obtain a fresh CSRF token and include X-Pay-Channel: 1."],"schema":"wellmanifest.logs/error/v1","severity":"ERROR","title":"Missing X-Pay-Channel or mismatched X-CSRF header","verification":["Confirm authenticated UI requests carry valid X-Pay-Channel and X-CSRF headers and php tests/test_channel.php passes."],"version":1}
```

## Situation

`HTTP 403` returned by [`app/public/api.php`](../../app/public/api.php) on missing `X-Pay-Channel: 1` or mismatched `X-CSRF`.

## Meaning

CSRF validation blocked a request lacking valid session binding.

## Safe resolution

1. Refresh the authenticated channel page and submit the request with valid `X-Pay-Channel: 1` and `X-CSRF` headers.

## Verification

- Confirm `php tests/test_channel.php` passes and valid authenticated UI submissions succeed.

## Do not

- Do not disable `X-Pay-Channel` or `X-CSRF` verification.

## Related events

`validation_failed`, `error_raised`
