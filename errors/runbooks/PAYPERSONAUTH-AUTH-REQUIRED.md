# PAYPERSONAUTH-AUTH-REQUIRED: Unauthenticated access to pay.personauth.com

## Error DSL

```log-error-dsl
{"category":"SECURITY","causes":["Browser or client requested https://pay.personauth.com/ without an active authenticated PersonAuth OIDC session."],"code":"PAYPERSONAUTH-AUTH-REQUIRED","doNot":["Do not disable the mandatory HTTP 401 gate or bypass PersonAuth OIDC + PKCE login on pay.personauth.com."],"meaning":"ChannelAuth rejected unauthenticated access to pay.personauth.com with HTTP 401.","owner":"service:pay-personauth-com","relatedEventTypes":["validation_failed","error_raised"],"remediation":["Authenticate via /api.php?op=auth/login (PersonAuth OIDC + PKCE, client_id pay-personauth-com) and retry."],"schema":"wellmanifest.logs/error/v1","severity":"ERROR","title":"Unauthenticated access to pay.personauth.com","verification":["Confirm curl -s -o /dev/null -w '%{http_code}' https://pay.personauth.com/ returns 401 and authenticated flow redirects cleanly."],"version":1}
```

## Situation

`HTTP 401` returned by [`app/lib/ChannelAuth.php`](../../app/lib/ChannelAuth.php) / [`app/public/index.php`](../../app/public/index.php).

## Meaning

Unauthenticated access to the payment channel is blocked by design.

## Safe resolution

1. Complete login via `/api.php?op=auth/login` using PersonAuth OIDC + PKCE (`client_id: pay-personauth-com`).

## Verification

- Confirm unauthenticated `GET https://pay.personauth.com/` returns `HTTP 401` and `GET https://pay.personauth.com/api.php?op=healthz` returns `HTTP 200`.

## Do not

- Do not expose checkout routes without an active authenticated PersonAuth session.

## Related events

`validation_failed`, `error_raised`
