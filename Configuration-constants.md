SafeHouse reads these constants from `wp-config.php`. Add them above the line `/* That's all, stop editing! Happy publishing. */`. A constant always wins over the settings page; where it replaces a setting, that field is locked and says so. This page lists every constant in SafeHouse 0.2.0.

"On" for a true/false constant means defined and truthy: `define( 'SHOUSE_SAFE_MODE', true );`.

## Quick reference

| Constant | Type | Default | Section |
|---|---|---|---|
| [`SHOUSE_SAFE_MODE`](#shouse_safe_mode) | true/false | off | [General](#general) |
| [`SHOUSE_MODULES`](#shouse_modules) | array | none | [General](#general) |
| [`SHOUSE_LOCK_SETTINGS`](#shouse_lock_settings) | true/false | off | [General](#general) |
| [`SHOUSE_IGNORE_OVERLAPS`](#shouse_ignore_overlaps) | true/false | off | [General](#general) |
| [`SHOUSE_TRUSTED_PROXIES`](#shouse_trusted_proxies) | `'cloudflare'` or array | none | [Proxies](#proxies-and-visitor-addresses) |
| [`SHOUSE_PROXY_HEADER`](#shouse_proxy_header) | string | `HTTP_X_FORWARDED_FOR` | [Proxies](#proxies-and-visitor-addresses) |
| [`SHOUSE_LOGIN_ALLOWLIST`](#shouse_login_allowlist) | array | none | [Login limits](#login-limits) |
| [`SHOUSE_TURNSTILE_SITE_KEY`](#shouse_turnstile_site_key) | string | none | [Bot protection](#bot-protection) |
| [`SHOUSE_TURNSTILE_SECRET_KEY`](#shouse_turnstile_secret_key) | string | none | [Bot protection](#bot-protection) |
| [`SHOUSE_LOCKDOWN_UI_UNLOCK`](#shouse_lockdown_ui_unlock) | true/false | true | [Install lockdown](#install-lockdown) |
| [`SHOUSE_SMTP_HOST`](#shouse_smtp_host) | string | none | [SMTP mail](#smtp-mail) |
| [`SHOUSE_SMTP_PORT`](#shouse_smtp_port) | integer | `587` | [SMTP mail](#smtp-mail) |
| [`SHOUSE_SMTP_SECURE`](#shouse_smtp_secure) | string | `'tls'` | [SMTP mail](#smtp-mail) |
| [`SHOUSE_SMTP_USER`](#shouse_smtp_user) | string | none | [SMTP mail](#smtp-mail) |
| [`SHOUSE_SMTP_PASS`](#shouse_smtp_pass) | string | none | [SMTP mail](#smtp-mail) |
| [`SHOUSE_CLOUDFLARE_TOKEN`](#shouse_cloudflare_token) | string | none | [Cloudflare cache](#cloudflare-cache) |
| [`SHOUSE_CLOUDFLARE_ZONE`](#shouse_cloudflare_zone) | string | none | [Cloudflare cache](#cloudflare-cache) |
| [`SHOUSE_OBJECT_CACHE`](#shouse_object_cache) | true/false | true | [Redis object cache](#redis-object-cache) |
| [`WP_REDIS_*`](#wp_redis_-constants) | various | see below | [Redis object cache](#redis-object-cache) |
| [`SHOUSE_DISABLE_UPDATES`](#shouse_disable_updates) | true/false | off | [Updates](#updates) |
| [`SHOUSE_AUTO_UPDATE`](#shouse_auto_update) | true/false | true | [Updates](#updates) |

Constants for local development are listed under [Development only](#development-only).

## General

### `SHOUSE_SAFE_MODE`

Stops every module while on, without changing any setting. Also stops the SafeHouse Redis object cache. Use it to recover when a setting locks you out.

```php
define( 'SHOUSE_SAFE_MODE', true );
```

The file `wp-content/shouse-safe-mode` and `wp shouse safe-mode on` do the same. `wp shouse safe-mode off` removes the file but not this constant. See [Recover from a lockout](Recover-from-a-lockout).

### `SHOUSE_MODULES`

Forces modules on or off, whatever the settings page says. Keys are [module IDs](Modules#module-ids), values `true` or `false`. Modules not listed follow the settings page. A pinned module's switch is locked and shows "Pinned by SHOUSE_MODULES in wp-config.php." A module that is **Unavailable** does not run even when pinned on.

```php
define( 'SHOUSE_MODULES', [ 'lockdown' => true, 'scripts' => false ] );
```

See [Configure in wp-config](Configure-in-wp-config#pin-modules-on-or-off).

### `SHOUSE_LOCK_SETTINGS`

Makes the SafeHouse settings page read-only. Module buttons such as **Check now** still work, and WP-CLI commands still change saved settings.

```php
define( 'SHOUSE_LOCK_SETTINGS', true );
```

### `SHOUSE_IGNORE_OVERLAPS`

Runs SafeHouse features even where Wordfence, another plugin or `wp-config.php` already provides them. Without it, those features step aside and show "Handled by …, skipped here." Also makes Vulnerability alerts, Login limits and LiteSpeed page cache available when Wordfence or the LiteSpeed Cache plugin would otherwise make them **Unavailable**.

```php
define( 'SHOUSE_IGNORE_OVERLAPS', true );
```

See [Running with Wordfence](Running-with-Wordfence#run-both-anyway).

## Proxies and visitor addresses

### `SHOUSE_TRUSTED_PROXIES`

Tells SafeHouse which proxy sits in front of the site, so it can read the real visitor address. Replaces **Proxy in front of the site** on the settings page.

- `'cloudflare'`: trust Cloudflare's `CF-Connecting-IP` header on connections from Cloudflare's address ranges.
- An array of addresses and CIDR ranges: trust the header named by `SHOUSE_PROXY_HEADER` on connections from these addresses.
- Any other value: trust no proxy.

```php
define( 'SHOUSE_TRUSTED_PROXIES', 'cloudflare' );
define( 'SHOUSE_TRUSTED_PROXIES', [ '10.0.0.0/8', '203.0.113.10' ] ); // or this, not both
```

See [Behind Cloudflare or a proxy](Behind-Cloudflare-or-a-proxy).

### `SHOUSE_PROXY_HEADER`

The header that carries the visitor address, for proxies listed in `SHOUSE_TRUSTED_PROXIES` as an array. Written as PHP's `$_SERVER` key: upper case, dashes as underscores, `HTTP_` in front. Ignored with `'cloudflare'`. Default `HTTP_X_FORWARDED_FOR`.

```php
define( 'SHOUSE_PROXY_HEADER', 'HTTP_X_REAL_IP' );
```

## Login limits

### `SHOUSE_LOGIN_ALLOWLIST`

Addresses and CIDR ranges that [Login limits](Login-limits) never counts, locks out or pauses. Added to **Never lock out these addresses** on the settings page; both lists apply.

```php
define( 'SHOUSE_LOGIN_ALLOWLIST', [ '203.0.113.7', '198.51.100.0/24' ] );
```

## Bot protection

### `SHOUSE_TURNSTILE_SITE_KEY`

The Cloudflare Turnstile site key. Turnstile runs only when both keys are set. Cloudflare's test keys are refused unless `WP_ENVIRONMENT_TYPE` is `local`, `development` or `staging`.

```php
define( 'SHOUSE_TURNSTILE_SITE_KEY', '0x4AAAAAAAexample' );
```

### `SHOUSE_TURNSTILE_SECRET_KEY`

The Cloudflare Turnstile secret key, used by the server to check each form. Never shown on the settings page.

```php
define( 'SHOUSE_TURNSTILE_SECRET_KEY', '0x4AAAAAAAexample-secret' );
```

See [Bot protection](Bot-protection).

## Install lockdown

### `SHOUSE_LOCKDOWN_UI_UNLOCK`

Set to `false` to remove **Unlock installs for 30 minutes** from the settings page, so that only `wp shouse unlock` can unlock installs. Default: the button is shown.

```php
define( 'SHOUSE_LOCKDOWN_UI_UNLOCK', false );
```

See [Install lockdown](Install-lockdown).

## SMTP mail

The [SMTP mail](SMTP-mail) module reads its server and credentials only from these constants.

### `SHOUSE_SMTP_HOST`

The SMTP server. Required: without it, the module does not configure SMTP and mail goes through PHP's `mail()`.

### `SHOUSE_SMTP_PORT`

The SMTP port. Default `587`. Use `465` with `'ssl'`.

### `SHOUSE_SMTP_SECURE`

Encryption: `'tls'` (STARTTLS, the default), `'ssl'` (implicit TLS), or exactly `''` for none. Any other value sets no explicit encryption but still lets the connection upgrade to TLS when the server offers it.

### `SHOUSE_SMTP_USER`

The login for SMTP authentication. Without it, SafeHouse connects without logging in.

### `SHOUSE_SMTP_PASS`

The password for `SHOUSE_SMTP_USER`. Used only when `SHOUSE_SMTP_USER` is set.

```php
define( 'SHOUSE_SMTP_HOST', 'smtp.example.com' );
define( 'SHOUSE_SMTP_PORT', 587 );
define( 'SHOUSE_SMTP_SECURE', 'tls' );
define( 'SHOUSE_SMTP_USER', 'site@example.com' );
define( 'SHOUSE_SMTP_PASS', 'app-password' );
```

## Cloudflare cache

The [Cloudflare cache](Cloudflare-cache) module is **Unavailable** until both constants are set.

### `SHOUSE_CLOUDFLARE_TOKEN`

A Cloudflare API token allowed only to purge this zone's cache (Zone → Cache Purge).

### `SHOUSE_CLOUDFLARE_ZONE`

The zone ID from the Cloudflare dashboard: 32 hexadecimal characters. Any other value counts as missing.

```php
define( 'SHOUSE_CLOUDFLARE_TOKEN', 'your-api-token' );
define( 'SHOUSE_CLOUDFLARE_ZONE', '0123456789abcdef0123456789abcdef' );
```

## Redis object cache

### `SHOUSE_OBJECT_CACHE`

Set to `false` to switch the [Redis object cache](Redis-object-cache) off without removing its drop-in. WordPress then uses its own cache. `WP_REDIS_DISABLED` set to `true` does the same.

```php
define( 'SHOUSE_OBJECT_CACHE', false );
```

### `WP_REDIS_*` constants

The Redis connection. These are the names the Redis Object Cache plugin uses, so a site can switch between the two. SafeHouse reads only these:

| Constant | Default | Meaning |
|---|---|---|
| `WP_REDIS_SCHEME` | `tcp` | `tcp`, `tls` or `unix` |
| `WP_REDIS_HOST` | `127.0.0.1` | Server address |
| `WP_REDIS_PORT` | `6379` | Server port |
| `WP_REDIS_PATH` | `/var/run/redis/redis.sock` | Socket path, with `unix` |
| `WP_REDIS_PASSWORD` | none | A password, or `[ 'user', 'password' ]` |
| `WP_REDIS_DATABASE` | `0` | Database number |
| `WP_REDIS_TIMEOUT` | `1` | Connect timeout in seconds |
| `WP_REDIS_READ_TIMEOUT` | `1` | Read timeout in seconds |
| `WP_REDIS_PREFIX` | derived from the site | Key prefix; SafeHouse adds `wph:` |
| `WP_CACHE_KEY_SALT` | none | Used as the prefix when `WP_REDIS_PREFIX` is not set |
| `WP_REDIS_DISABLED` | off | `true` switches the cache off |

Other `WP_REDIS_*` constants, such as `WP_REDIS_MAXTTL` or cluster and sentinel settings, are not supported.

## Updates

### `SHOUSE_DISABLE_UPDATES`

Turns update checks off completely. Use it on sites deployed from git or rsync, where the next deploy would undo an update. See [Deploy with git or CI](Deploy-with-git-or-CI).

```php
define( 'SHOUSE_DISABLE_UPDATES', true );
```

### `SHOUSE_AUTO_UPDATE`

Set to `false` so that SafeHouse no longer switches on background updates for itself. Updates are still offered on the **Plugins** and **Updates** screens. See [Signed updates](Signed-updates#background-updates).

```php
define( 'SHOUSE_AUTO_UPDATE', false );
```

## Development only

These constants work only when `WP_ENVIRONMENT_TYPE` is `local` or `development`. On any other site SafeHouse ignores them.

| Constant | Meaning |
|---|---|
| `SHOUSE_UPDATE_URL` | Another release manifest address, for testing updates |
| `SHOUSE_UPDATE_PUBLIC_KEYS` | An array of base64 public keys that replace the release key |
| `SHOUSE_ADVISORY_URL` | Another vulnerability data index address |
| `SHOUSE_ADVISORY_PUBLIC_KEYS` | An array of base64 public keys for the vulnerability data |
| `SHOUSE_CLOUDFLARE_API` | Another Cloudflare API base address, for a mock server |

## WordPress constants SafeHouse respects

| Constant | Effect in SafeHouse |
|---|---|
| `DISALLOW_FILE_MODS` | [Install lockdown](Install-lockdown) is **Unavailable**, because WordPress already blocks installs and updates. Hardening's file editor switch shows "Handled by wp-config.php, skipped here." |
| `DISALLOW_FILE_EDIT` | Hardening's file editor switch shows "Handled by wp-config.php, skipped here." |
| `DISALLOW_UNFILTERED_HTML` | [Header and footer scripts](Header-and-footer-scripts) is **Unavailable**. |
| `WP_ENVIRONMENT_TYPE` | Allows Turnstile test keys outside `production`, and the development-only constants on `local` and `development`. WordPress treats a site without it as `production`. |
| `AUTH_KEY`, `AUTH_SALT`, `SECURE_AUTH_KEY`, `NONCE_KEY`, `DB_PASSWORD` | Used to sign Login limits device cookies, the Bot protection honeypot proof and Redis cache values. Changing them invalidates all three: browsers get new device cookies at their next login, cached pages with honeypot forms need a cache purge, and the Redis cache refills. |

## Names from WPHouse

Every `WPHOUSE_*` constant from before version 0.2.0 still works as its `SHOUSE_*` twin. When both are defined, the `SHOUSE_*` one wins. See [Upgrade from WPHouse](Upgrade-from-WPHouse).

## Related pages

- [Configure in wp-config](Configure-in-wp-config)
- [Command line reference](Command-line-reference)
- [Modules](Modules)
