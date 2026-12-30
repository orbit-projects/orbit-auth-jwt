# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove dependency-manifest and source-path inventories from the architecture guide.

- Exercise claim mapping, required claims, and malformed-claim handling with real signed JWTs
  instead of replacing the imported PyJWT module in tests.
- Remove stale local results and current distribution-status wording from project documentation.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Remove checkout-specific installation instructions from public documentation.
- Add `PyJWTVerifier`, an `orbit-auth` `TokenVerifier` adapter with explicit algorithm, issuer, and
  audience requirements, bounded input and policy metadata, and payload-safe `Token` results.
- Support HMAC verification by default and RSA, ECDSA, PSS, and EdDSA verification through the
  optional `asymmetric` extra. The adapter does not issue tokens, manage keys, fetch JWKS, or check
  revocation.
- Document the supported CPython 3.11–3.14 range.
