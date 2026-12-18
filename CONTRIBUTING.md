# AnotherMe Applications

This repository is the canonical catalog for AnotherMe applications, both first-party
and community. Adding or updating an application happens via pull request - the PR is
the review gate.

## Submitting an application

1. Create an application repository containing the app code, its migrations,
   a `plugin.json` manifest, a hashed `requirements.txt` lock, tests and a
   production `Dockerfile` (non-root, healthcheck, `/data` volume). The
   contract is HTTP/OpenAPI + MCP + OCI; the Python SDK in the AnotherMe
   repository is convenience, not a wire requirement.
2. Publish a multi-arch image (`linux/amd64`, `linux/arm64`) to a registry and
   note its immutable digest, e.g. `ghcr.io/you/my-app@sha256:...`.
3. Open a PR adding an entry to `apps.json`, generated from your
   `plugin.json` plus the digest rather than typed by hand.

## Review checklist

Reviewers verify, before merging:

- [ ] `id` matches the manifest and is reverse-DNS; `io.anotherme.*` is reserved for first-party entries
- [ ] `image` is `repository@sha256:...` and `digest` equals the digest in `image`
- [ ] The image exists, is multi-arch, and was built from the tagged source in `source_repository`
- [ ] Declared permissions match what the code actually uses (`llm`, `chat`, `notifications`, `mcp`)
- [ ] The container runs non-root, has no Docker socket, and receives no provider key
- [ ] Secret settings are `writeOnly` and none has a default
- [ ] Migrations are additive and data-preserving
- [ ] `requirements.txt` is hash-locked
- [ ] The app's tests pass in the image
- [ ] A license is present

## Updating an application

Publish the new release, then bump that entry's `version`, `image` and
`digest` in a PR. Core refreshes this catalog on explicit request, so users do
not need a Core rebuild to discover an update. Users only ever install releases
listed here - pinning is the point of curation.
