# Orbit Auth JWT: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
pip-audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

The test suite uses local keys for deterministic verification cases. External key rotation/JWKS
behavior and identity-provider interoperability need separate integration validation. Hosted CI
installs each built archive into an isolated target and checks imports; this does not verify a clean
install against separately released Orbit Auth dependencies.

## Release readiness

Orbit Auth JWT is an unpublished `0.1.0` alpha package. The upstream repository has no version tag
or GitHub release. Its CI builds a wheel and source distribution but has no package-publishing job;
these builds do not verify artifact installation or release provenance.

Before a first release:

- Update the package version and replace the `Unreleased` changelog heading with a dated entry.
  Review the CPython range, `orbit-auth` and PyJWT dependency bounds, and the optional asymmetric
  extra metadata.
- Require the hosted CPython 3.11–3.14 matrix, dependency audit, and wheel/source builds on the exact
  release commit.
- Install the built wheel and source distribution in clean environments with and without the
  asymmetric extra. Verify the packaged README, metadata, and documented import/verification example
  against released Orbit Auth dependencies.
- Review supported algorithm allowlists, key-family separation, issuer/audience policy, sanitized
  failures, and the documented limits around key distribution, rotation, JWKS, and revocation.
- Add and review a protected publishing workflow that records build provenance and uses short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Hosted CI now installs each built archive into a separate temporary target without resolving
dependencies and verifies imports from both targets. This does not validate a clean install against
separately published Orbit Auth and Core releases.

Until those gates and the publishing workflow are in place, do not publish from a local checkout or
describe this package as a published release.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
