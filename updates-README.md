# Managed connector update feed (frozen)

The device-local update feed and npm connector versions are frozen. Installed clients still read the signed catalog, signatures, acceptance records, and artifacts at the published locations. For supported hosted connections, see the [migration guide](https://withlaplace.com/docs#migrate-local-library-connectors-to-the-laplace-extension).

## What installed clients read

Desktop and Laplace Local consume `updates/stable.json` and its detached signature
`updates/stable.json.sig`, verified against the pinned Laplace Ed25519 key
(`scripts/pinned-update-key.txt`). The version-1 catalog has `schemaVersion`, an
increasing `sequence`, and `releases`. Each release names a connector `id`,
`version`, per-connector `sequence`, `mode` (`tethered` or `background-browser`),
`channel`, `platforms`, `minDesktop`, `minCli`, revisions, `qualified`,
`qualificationSha256` (a record in `updates/acceptance/`), the Git `commit`, the
artifact `directory` under `updates/artifacts/`, and the `files` inventory clients
check before installing. Large executables may be stored as `.gz` transport files
with a `compressed` receipt. Catalogs cannot change browser modes, commands,
accounts, credentials or configuration, and automatic execution stays behind
`LAPLACE_AUTOMATIC_UPDATES_V1`, explicit opt-in and the client's other safeguards.

## Remaining tools

`scripts/sign-update-catalog.mjs`, `scripts/update-acceptance.mjs` and
`scripts/prepare-update-artifact.mjs` are kept only so the existing signed feed and
its acceptance records can still be checked and understood; their tests run with
`node --test scripts/update-release.test.mjs`.
