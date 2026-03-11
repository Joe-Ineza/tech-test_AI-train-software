## What was the bug?
API requests with `api=True` did not refresh tokens when `oauth2_token` was a dictionary (or any non-`OAuth2Token` object), so the `Authorization` header was missing.

## Why did it happen?
The refresh condition only handled two cases: missing token, or expired `OAuth2Token`. A dict token shape bypassed refresh and also bypassed header assignment, because headers are only set when the token is an `OAuth2Token` instance.

## Why does your fix actually solve it?
The client now refreshes whenever the token is not an `OAuth2Token` or when it is expired. This guarantees API calls always operate with a valid `OAuth2Token` before header injection. The regression tests verify this for dict and unexpected token types.

## What’s one realistic case / edge case your tests still don’t cover?
The tests do not validate behavior when `refresh_oauth2()` fails (for example, network or auth server errors). Production code should handle and surface refresh failures clearly.
