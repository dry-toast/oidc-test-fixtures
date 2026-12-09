# oidc-test-fixtures

Static OpenID Connect discovery documents and public JWKS, used as fixtures for
integration testing of OIDC relying-party implementations.

Each subdirectory is an independent issuer exposing:

- `/.well-known/openid-configuration`
- `/jwks.json`

Public keys only. Some fixtures are intentionally unusual (duplicate JSON members,
repeated key ids) in order to exercise parser and key-selection behaviour.
