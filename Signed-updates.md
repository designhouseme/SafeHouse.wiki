SafeHouse installs an update only when the release manifest carries a valid Ed25519 signature and the downloaded package matches the checksum in that manifest. This page explains where updates come from, how a release is built and signed, what the site checks, and what a valid signature does and does not prove.

## Where updates come from

SafeHouse is not in the WordPress.org plugin directory. Its plugin header names its own update host (`Update URI: https://updates.designhouse.me/shouse/`), so WordPress asks only that host about SafeHouse updates and never looks up the `shouse` slug on WordPress.org. A plugin with a lookalike name there cannot replace it.

The update host, `updates.designhouse.me`, is a read-only Cloudflare Worker. It serves a fixed list of files from a private storage bucket: the release manifest, its signature, the release ZIPs and the vulnerability data. Every other path answers 404.

## What the site checks

1. When WordPress checks for plugin updates, SafeHouse downloads `manifest.json` and `manifest.json.sig` from the update host.
2. It verifies the Ed25519 signature over the exact bytes of the manifest, with the public key built into the installed plugin. If the signature is invalid, no update is offered.
3. It checks that the manifest is for SafeHouse and that its fields are well formed: a version number, a 64-character SHA-256 checksum and an HTTPS download address.
4. Only then does WordPress show the update.
5. When WordPress downloads the package, SafeHouse checks that the download address is the one in the signed manifest, downloads the ZIP itself and compares its SHA-256 checksum with the manifest. On any mismatch it deletes the file and cancels the update.

The verified manifest is cached for 3 hours, and a failed check for 1 hour.

Each step is written to the [activity log](Alerts-and-reports#activity-log): `update_verified` (info) when a package passes, and `update_rejected` (critical) when something is refused.

| What went wrong | What you see |
|---|---|
| The manifest signature is invalid | No update is offered. The activity log shows "SafeHouse update manifest has an invalid signature", and `wp shouse update-check` reports "Manifest signature is invalid." |
| The package address is not the signed one | The update fails with "This SafeHouse package is not listed in the signed release manifest. Update cancelled." |
| The package checksum does not match | The update fails with "The downloaded SafeHouse package does not match the signed checksum. Update cancelled." |

An invalid manifest signature shows no message on the **Plugins** or **Updates** screens; the site sees no update. If you expect a release and do not see it, look at the activity log or run `wp shouse update-check`.

## Background updates

SafeHouse switches on WordPress's background updates for itself, so a signed security fix arrives without anyone clicking. To leave the decision to WordPress's own auto-update setting, add this to `wp-config.php`:

```php
define( 'SHOUSE_AUTO_UPDATE', false );
```

To stop update checks entirely, for example on sites deployed from git, use `SHOUSE_DISABLE_UPDATES`. See [Deploy with git or CI](Deploy-with-git-or-CI).

## How a release is built and signed

1. A maintainer runs `./dev/release.sh x.y.z` on a clean `main` branch. It requires a `## x.y.z` section in `CHANGELOG.md`, sets the version, runs the linters, commits "Release x.y.z" and creates the tag `vx.y.z`.
2. Pushing the tag starts the [Release workflow](https://github.com/designhouseme/SafeHouse/blob/main/.github/workflows/release.yml) in GitHub Actions. Its first job runs the linters and a test build with a throwaway key, without access to any secret.
3. The second job runs only after a maintainer approves the protected `release` environment, which holds the signing key.
4. The build takes the `plugin/` folder from the tag, adds the license, and packs the files in a fixed order with fixed timestamps, so the same tag always gives the same ZIP. It writes the manifest with the ZIP's SHA-256 checksum, signs it, verifies the signature, and refuses to continue if the key is not one the tag's own code trusts.
5. The same three files, `shouse-x.y.z.zip`, `manifest.json` and `manifest.json.sig`, go to the update host and to a GitHub release, where anyone can check them: [Verify a download](Verify-a-download).

The private key exists only in the protected GitHub environment and in an offline backup.

SafeHouse 0.2.0 was released shortly before this workflow existed. It was built and signed with the earlier version of the same build script, which did not yet add the license file to the ZIP. [Verify a download](Verify-a-download#rebuild-the-zip-from-source) shows how to rebuild it byte for byte.

## The release key

The public key built into SafeHouse 0.2.0, added on 2026-10-06:

```text
SOrVjhZX5PC6q78ohxcoO9zqcll7YarqDyF6hQ6knBg=
```

The key list lives in `PUBLIC_KEYS` in [`plugin/src/Core/Updater.php`](https://github.com/designhouseme/SafeHouse/blob/main/plugin/src/Core/Updater.php). When the key changes, one release trusts both the old and the new key, and later releases trust only the new one. Install updates as they come: a site that skips the release that introduced a new key cannot verify later releases and needs one update by hand.

[Vulnerability alerts](Vulnerability-alerts) data is signed with a separate key. The updater never trusts that key, so the vulnerability data pipeline cannot sign a plugin update.

## What a valid signature proves

A valid signature and a matching checksum prove that the package is the one signed with the SafeHouse release key, and that nobody changed it afterwards: not the update host, not a CDN, not anyone on the network. Someone who takes over the update host still cannot ship code, because they do not have the private key.

They do not prove:

- that the code is free of bugs or vulnerabilities
- anything about a ZIP you upload by hand on the **Plugins** screen: SafeHouse does not check those. [Verify it yourself](Verify-a-download) first.
- anything if the private key itself is stolen; that is why it is kept only in a protected environment that needs a maintainer's approval
- anything about a copy deployed from git: SafeHouse does not update a git working copy at all

## Related pages

- [Verify a download](Verify-a-download)
- [Deploy with git or CI](Deploy-with-git-or-CI)
- [Scope and limits](Scope-and-limits)
- [Development and releases](Development-and-releases)
