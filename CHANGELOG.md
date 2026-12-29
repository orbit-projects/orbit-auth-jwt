# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove stale local test, lint, type-check, audit, and build results from project documentation, including the remaining architecture status claim.
- Align architecture installation examples with the unpublished local workspace distribution.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Document local workspace installation for the unpublished Auth JWT adapter.
- Add `PyJWTVerifier`, an `orbit-auth` `TokenVerifier` adapter with explicit algorithm, issuer, and
  audience requirements, bounded input and policy metadata, and payload-safe `Token` results.
- Support HMAC verification by default and RSA, ECDSA, PSS, and EdDSA verification through the
  optional `asymmetric` extra. The adapter does not issue tokens, manage keys, fetch JWKS, or check
  revocation.
- Document the supported CPython 3.11–3.14 range.
