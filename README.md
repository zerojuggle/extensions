# Comms House extension index

This repository (`andrebaaij/comms-house-extensions`) lists the extensions the Comms House app offers under
Settings › Extensions › Available. It holds no extension code: `extensions.toml` pins each extension to a git
repository and a full commit. CI builds every pinned commit, packages it, signs it, and publishes to GitHub Pages:

- `index.json` + `index.json.sig`: id, version, kinds, permissions, artifact URLs + sha256, publisher, minimum app version, source pin
- `revoked.json` + `revoked.json.sig`: revoked extensions, versions and keys (from `revoked.toml`)
- `pkgs/<id>-<version>-<platform>.tar.gz`

The app fetches `https://andrebaaij.github.io/comms-house-extensions/index.json` (override with
`COMMS_EXTENSIONS_INDEX`), checks the signature against the registry root key pinned in the app, caches it,
and enforces `revoked.json` at every start, offline too.

## Keys

- **Root key**: made once, offline, with `comms-registry keygen-root --out <dir>`. The public key goes into
  `PINNED_ROOT_KEYS` in `crates/comms-core/src/extensions.rs` of the main repo and into the repository variable
  `REGISTRY_ROOT_PUBLIC_KEY`. The secret `root.key` never touches CI or a networked machine.
- **CI subkey**: `comms-registry keygen-subkey --root root.key --name ci-2027-01 --not-after 2027-07-01T00:00:00Z --out <dir>`.
  Store `subkey.key` as secret `REGISTRY_SUBKEY` and `subkey.cert.json` as secret `REGISTRY_SUBKEY_CERT`.
  Rotate before it expires. If it leaks: add its fingerprint to `revoked.toml` under `[[key]]`, make a new subkey, update the secrets.

## Adding or updating an extension

Open a PR changing `extensions.toml` (a new `[[extension]]` or a new `commit`). `check.yml` validates it and does a dry
build. Review: data-only extensions get the automated checks (no code, no remote URLs); connectors need a human review
of the code and of any network permission. After merge, `publish.yml` builds and publishes.

## Publishing this repo

See "Publishing the index repo" in `docs/extensions.md` of the main repository.
