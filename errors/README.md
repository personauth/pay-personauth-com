# Katalog błędów `personauth/pay-personauth-com`

Maszynowo weryfikowany katalog błędów zgodny ze standardem `wellmanifest/logs`: [`catalog.v1.json`](catalog.v1.json).

| Kod błędu | HTTP | Znaczenie | Runbook |
| --- | --- | --- | --- |
| `PAYPERSONAUTH-AUTH-REQUIRED` | `401` Auth | Niezalogowany dostęp do kanału `pay.personauth.com` | [PAYPERSONAUTH-AUTH-REQUIRED](runbooks/PAYPERSONAUTH-AUTH-REQUIRED.md) |
| `PAYPERSONAUTH-CSRF-INVALID` | `403` CSRF | Brak nagłówka `X-Pay-Channel: 1` lub niezgodny `X-CSRF` | [PAYPERSONAUTH-CSRF-INVALID](runbooks/PAYPERSONAUTH-CSRF-INVALID.md) |
| `PAYPERSONAUTH-ROUTER-UNAVAILABLE` | `502` Router | Router `api.prototypowanie.pl` niedostępny lub brak sekretu HMAC | [PAYPERSONAUTH-ROUTER-UNAVAILABLE](runbooks/PAYPERSONAUTH-ROUTER-UNAVAILABLE.md) |
