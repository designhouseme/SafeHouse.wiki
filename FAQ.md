Short answers to common questions. Each answer links to the page that covers the topic in full.

## Can I use SafeHouse with Wordfence?

Yes. When Wordfence is active, the SafeHouse features it already provides step aside on their own, so the two never do the same job twice. See [Running with Wordfence](Running-with-Wordfence).

## Can SafeHouse be the only security plugin on my site?

Yes, with limits. With its default modules SafeHouse hardens WordPress, limits logins, warns about known vulnerabilities and reports risky changes. It has no firewall, no malware scanner and no two-factor login. See [Scope and limits](Scope-and-limits).

## Does SafeHouse send data about my site anywhere?

No telemetry. SafeHouse contacts WordPress.org for plugin status, the Design House update host for signed updates and vulnerability data, and Cloudflare only if you set up Turnstile or Cloudflare cache clearing. The site never sends its plugin list for vulnerability checks. See [Data and privacy](Data-and-privacy).

## Where do SafeHouse updates come from?

From the Design House update host, `updates.designhouse.me`, not from WordPress.org. WordPress installs an update only when its Ed25519 signature and checksum match. See [Signed updates](Signed-updates).

## Which WordPress, PHP and WooCommerce versions does SafeHouse need?

WordPress 6.6 or later and PHP 8.1 or later. SafeHouse 0.2.0 is tested up to WordPress 7.1. WooCommerce is optional; when present, SafeHouse supports WooCommerce 9.0 and later, with HPOS and the block checkout.

## Does SafeHouse work on multisite?

On single sites. Network activation is refused with "SafeHouse 0.x supports single sites only. Activate it per site instead of network-wide." You can activate it on each site of a network separately.

## How do I switch SafeHouse off without wp-admin?

Create an empty file named `shouse-safe-mode` in `wp-content`, add `define( 'SHOUSE_SAFE_MODE', true );` to `wp-config.php`, or run `wp shouse safe-mode on`. Every module stops until you undo it. See [Recover from a lockout](Recover-from-a-lockout).

## Which plugins can I remove after installing SafeHouse?

[Plugin health](Plugin-health) tells you on your own site. The full list of plugins SafeHouse recognises, and what to carry over from each, is on [Replacing other plugins](Replacing-other-plugins).

## In which languages is SafeHouse available?

English and Polish.

## Under which license is SafeHouse published?

The Apache License 2.0. Releases up to 0.2.0 were published under GPL-2.0-or-later. See the [LICENSE](https://github.com/designhouseme/SafeHouse/blob/main/LICENSE) file.

## Related pages

- [Troubleshooting](Troubleshooting)
- [Get started](Get-started)
