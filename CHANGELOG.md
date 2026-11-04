# Changelog

## 1.0.3 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## 1.0.0

- Fix protocol-case handling for hostless URLs (upstream #32).
- Respect slashes:false when formatting protocol-less hostnames (upstream #48).
- Start Stackline maintenance of the documented upstream API.
- Preserve and verify published runtime files and TypeScript declarations.
- Run upstream functional suites against both source and the final package.
- Publish the reviewed CI artifact through GitHub Actions with provenance and immutable release evidence.

- Encode every hash in query strings, preventing accidental fragment creation. Preserve the single username/password separator with an explicit, tested operation.
