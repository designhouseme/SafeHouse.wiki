<p align="center"><img src="images/hero.png" width="720" alt="SafeHouse: plugins replaced by modules, one switch each"></p>

**SafeHouse is one WordPress plugin instead of the single-purpose ones most sites collect over time.** Hardening, login limits, bot protection, install lockdown, change and vulnerability alerts, page and object caching, and the everyday tweaks people usually install a separate plugin for. Each feature is a module with its own switch. SafeHouse works as the only security plugin on a site, next to Wordfence, and in WooCommerce shops. It has no firewall and no malware scanner: [Scope and limits](Scope-and-limits) explains what it leaves to other tools.

> [!IMPORTANT]
> Locked out after changing a setting? Go to [Recover from a lockout](Recover-from-a-lockout).

These pages describe SafeHouse 0.2.0. It needs WordPress 6.6 or later and PHP 8.1 or later. [Download the latest release](https://github.com/designhouseme/SafeHouse/releases/latest).

## Start here

- [Get started](Get-started): install SafeHouse, choose who gets alerts, review the default modules, and check that it works. About ten minutes.
- [Modules](Modules): all 15 modules with their IDs, defaults and status badges.
- [Scope and limits](Scope-and-limits): what SafeHouse protects against, what it does not do, and who is responsible for what.

## I run a WordPress site

Install SafeHouse, then switch on what your site needs and remove the plugins it replaces.

- [Running with Wordfence](Running-with-Wordfence): which SafeHouse features step aside, and when
- [Behind Cloudflare or a proxy](Behind-Cloudflare-or-a-proxy): real visitor addresses for login limits and the activity log
- [Replacing other plugins](Replacing-other-plugins): which plugins a module replaces, and what to carry over
- [Alerts and reports](Alerts-and-reports): what you are e-mailed about, the activity log and Site Health

## I manage sites for clients or host them

Keep the configuration in code and make deployments quiet.

- [Configure in wp-config](Configure-in-wp-config): pin modules with `SHOUSE_MODULES`, lock the settings page, keep secrets out of the database, copy settings between sites
- [Deploy with git or CI](Deploy-with-git-or-CI): `SHOUSE_DISABLE_UPDATES`, `wp shouse watch accept`, cache purges after a deploy
- [Configuration constants](Configuration-constants): every `SHOUSE_*` and `WP_REDIS_*` constant
- [Command line reference](Command-line-reference): every `wp shouse` command

## I develop themes, plugins or SafeHouse itself

- [Developer hooks](Developer-hooks): the `shouse_content_changed` action, scheduled hooks, error codes and form fields
- [Signed updates](Signed-updates) and [Verify a download](Verify-a-download): how releases are signed, and how to check and rebuild one
- [Development and releases](Development-and-releases): the dev environment, adding a module, the release process

## Modules

| Group | Modules |
|---|---|
| Security | [Hardening](Hardening) · [Login limits](Login-limits) · [Bot protection](Bot-protection) · [Install lockdown](Install-lockdown) |
| Alerts | [Change alerts](Change-alerts) · [Plugin health](Plugin-health) · [Vulnerability alerts](Vulnerability-alerts) |
| Performance | [LiteSpeed page cache](LiteSpeed-page-cache) · [Cloudflare cache](Cloudflare-cache) · [Redis object cache](Redis-object-cache) |
| WooCommerce | [Omnibus price history](Omnibus-price-history) |
| Site tools | [SMTP mail](SMTP-mail) · [Header and footer scripts](Header-and-footer-scripts) · [Duplicate posts and pages](Duplicate-posts-and-pages) · [Maintenance mode](Maintenance-mode) · [Tweaks](Tweaks) |

## Help

- [Troubleshooting](Troubleshooting): problems by the message you see
- [FAQ](FAQ): short answers to common questions
- [Upgrade from WPHouse](Upgrade-from-WPHouse): for sites that ran SafeHouse under its earlier name
- Found a bug? [Open an issue](https://github.com/designhouseme/SafeHouse/issues/new). Found a security problem? Report it privately on the repository's [Security tab](https://github.com/designhouseme/SafeHouse/security), never in a public issue.
