SafeHouse adds the `wp shouse` command group to [WP-CLI](https://wp-cli.org/). This page lists every command in SafeHouse 0.2.0. Run `wp help shouse` on a site to see the commands available there.

Some commands always exist. Others belong to a module and exist only while that module is **Running**: not when it is off or **Unavailable**, and not in safe mode. Calling a module command that does not exist ends with an error such as:

```text
Error: 'cache' is not a registered subcommand of 'shouse'. See 'wp help shouse' for available subcommands.
```

Commands that take `--format` accept `table` (the default), `json`, `csv` and `yaml`.

## Quick reference

| Command | What it does | Exists |
|---|---|---|
| [`wp shouse status`](#wp-shouse-status) | Lists modules, whether each is enabled and running, and overlaps | Always |
| [`wp shouse module`](#wp-shouse-module) | Switches a module on or off | Always |
| [`wp shouse safe-mode`](#wp-shouse-safe-mode) | Turns safe mode on or off | Always |
| [`wp shouse log`](#wp-shouse-log) | Shows recent activity log entries | Always |
| [`wp shouse update-check`](#wp-shouse-update-check) | Checks the update host now | Always |
| [`wp shouse object-cache`](#wp-shouse-object-cache) | Installs, removes and inspects the Redis object cache | Always |
| [`wp shouse login`](#wp-shouse-login) | Shows and lifts login lockouts | Login limits running |
| [`wp shouse unlock`, `wp shouse lock`](#wp-shouse-unlock-and-wp-shouse-lock) | Unlocks or locks plugin and theme installs | Install lockdown running |
| [`wp shouse watch`](#wp-shouse-watch) | Checks for changes, or accepts the current state | Change alerts running |
| [`wp shouse plugin-health`](#wp-shouse-plugin-health) | Shows the plugin health report | Plugin health running |
| [`wp shouse vulnerabilities`](#wp-shouse-vulnerabilities) | Shows known vulnerabilities in installed software | Vulnerability alerts running |
| [`wp shouse cache purge`](#wp-shouse-cache-purge) | Clears the LiteSpeed page cache | LiteSpeed page cache running |
| [`wp shouse cloudflare purge`](#wp-shouse-cloudflare-purge) | Clears the whole Cloudflare cache | Cloudflare cache running |
| [`wp shouse omnibus`](#wp-shouse-omnibus) | Shows the Omnibus price history | Omnibus price history running |

## `wp shouse status`

Shows every module, whether it is enabled and whether it is running.

```sh
wp shouse status [--format=<format>]
```

Columns:

| Column | Meaning |
|---|---|
| `module` | The [module ID](Modules#module-ids) |
| `enabled` | `yes` when switched on (by the settings page or `SHOUSE_MODULES`) |
| `running` | `yes` when it runs on this site right now |
| `source` | `settings`, or `SHOUSE_MODULES` when `wp-config.php` pins it |
| `overlaps` | Fields another plugin covers, as `field: provider`, for example `user_enumeration: Wordfence` |

In safe mode the command first warns `Warning: Safe mode is on: no module is running.`

## `wp shouse module`

Switches a module on or off. Same as the switch on the settings page.

```sh
wp shouse module enable <module>
wp shouse module disable <module>
```

`<module>` is a module ID from `wp shouse status`. Output: `Success: login_limits disabled.`

- An unknown ID ends with `Error: Unknown module: <id>`.
- A module pinned by `SHOUSE_MODULES` gives the warning "<id> is pinned by SHOUSE_MODULES in wp-config.php; the saved setting has no effect." The saved setting still changes.
- The command does not check whether the module is available: an **Unavailable** module is saved as enabled but does not run.
- `SHOUSE_LOCK_SETTINGS` does not apply to this command.
- Like any settings change, it writes "Settings changed: …" to the activity log and clears the LiteSpeed and Cloudflare page caches when those modules run.

## `wp shouse safe-mode`

Turns safe mode on or off. Safe mode stops every module without changing settings.

```sh
wp shouse safe-mode on
wp shouse safe-mode off
```

- `on` creates the empty file `wp-content/shouse-safe-mode` and prints `Success: Safe mode on.`
- `off` deletes `wp-content/shouse-safe-mode` and the older `wp-content/wphouse-safe-mode`, and prints `Success: Safe mode off.` If `SHOUSE_SAFE_MODE` is still defined in `wp-config.php`, it warns "SHOUSE_SAFE_MODE is still defined in wp-config.php." and safe mode stays on.
- Both are written to the activity log.

See [Recover from a lockout](Recover-from-a-lockout).

## `wp shouse log`

Shows recent [activity log](Alerts-and-reports#activity-log) entries, newest first.

```sh
wp shouse log [--limit=<limit>] [--format=<format>]
```

`--limit` defaults to 20, with a maximum of 500. Columns: `time` (UTC), `event`, `severity`, `user` (user ID, `0` for none), `ip` and `message`.

```text
time                 event             severity  user  ip         message
2026-10-07 11:24:41  safe_mode         info      0     127.0.0.1  Safe mode turned off from WP-CLI
2026-10-07 11:24:36  safe_mode         warning   0     127.0.0.1  Safe mode turned on from WP-CLI
2026-10-07 11:24:33  settings_changed  info      0     127.0.0.1  Settings changed: login_limits (on)
```

## `wp shouse update-check`

Checks the update host now, ignoring the cached manifest, and verifies the signed manifest.

```sh
wp shouse update-check
```

Prints the installed version and the latest signed release, then `Success: Update available: x.y.z` or `Success: Up to date.` Errors:

| Error | Cause |
|---|---|
| `Updates are disabled by SHOUSE_DISABLE_UPDATES.` | The constant is set. |
| `This is a git checkout; updates are disabled so they cannot overwrite it.` | SafeHouse runs from a git working copy. |
| `Manifest signature is invalid.` | The manifest is not signed with a trusted key. See [Signed updates](Signed-updates). |
| `HTTP <code> for <address>` | The update host could not be reached or answered with an error. |

## `wp shouse object-cache`

Installs, removes and inspects the SafeHouse [Redis object cache](Redis-object-cache). Exists even in safe mode.

```sh
wp shouse object-cache enable
wp shouse object-cache disable
wp shouse object-cache status
wp shouse object-cache flush
```

| Subcommand | What it does |
|---|---|
| `enable` | Checks that Redis answers, clears this site's old keys and installs the `object-cache.php` drop-in. Refuses when another plugin's drop-in is installed. |
| `disable` | Removes the drop-in and this site's keys from Redis. |
| `status` | Shows the drop-in (`none`, `ours` or `other`), the PhpRedis version, the connection, and, while the cache runs, the key prefix and the number of keys. |
| `flush` | Drops this site's keys from Redis. Never the whole Redis database. |

The PHP that runs WP-CLI needs the PhpRedis extension, like the web server's PHP. Details and messages are on [Redis object cache](Redis-object-cache).

## `wp shouse login`

Shows and lifts [Login limits](Login-limits) lockouts. Exists while Login limits runs.

```sh
wp shouse login status [--format=<format>]
wp shouse login unlock <address-or-login>
wp shouse login unlock --all
```

`status` lists current lockouts, up to 200, with the columns `kind` (`address` or `account (new devices)`), `subject` (the address, or `(hashed)` for accounts), `until` (UTC) and `lockouts`.

`unlock` lifts the lockout of an address (IPv6 addresses by their /64), or the pause of an account named by login or e-mail exactly as it was typed. `--all` lifts everything. Output: `Success: 1 lockout record(s) cleared.` Without an argument it ends with `Error: Name an address or account, or pass --all.`

## `wp shouse unlock` and `wp shouse lock`

Unlock and lock plugin and theme installs while [Install lockdown](Install-lockdown) runs.

```sh
wp shouse unlock [--minutes=<minutes>]
wp shouse lock
```

`--minutes` is 1 to 240, default 30. Output: `Success: Installs unlocked until 11:40.` (site time) and `Success: Installs locked.` Every unlock is logged and e-mailed to the alert recipients.

## `wp shouse watch`

Runs a [Change alerts](Change-alerts) check now, or accepts the current state as the new baseline.

```sh
wp shouse watch check
wp shouse watch accept
```

`check` prints each change, sends the alert e-mail when there are changes, and ends with `Success: No changes.` or the number of changes reported. `accept` prints `Success: Baseline updated.` Run `accept` at the end of deploy scripts: see [Deploy with git or CI](Deploy-with-git-or-CI).

## `wp shouse plugin-health`

Shows the [Plugin health](Plugin-health) report.

```sh
wp shouse plugin-health [--refresh] [--format=<format>]
```

`--refresh` asks WordPress.org first; without it, the stored report is shown (and fetched if there is none yet). Columns: `plugin`, `severity` and `finding`.

## `wp shouse vulnerabilities`

Shows known vulnerabilities in installed software, from [Vulnerability alerts](Vulnerability-alerts).

```sh
wp shouse vulnerabilities [--refresh] [--format=<format>]
```

`--refresh` downloads the vulnerability data first and e-mails new findings, like the scheduled check. Columns: `software`, `version`, `severity` (`critical` for urgent findings, otherwise `warning`), `cvss`, `fixed` and `title`.

## `wp shouse cache purge`

Clears the [LiteSpeed page cache](LiteSpeed-page-cache).

```sh
wp shouse cache purge
```

Prints `Success: Purge queued; LiteSpeed applies it with the next request to the site.` SafeHouse makes that request itself right away.

## `wp shouse cloudflare purge`

Clears the whole Cloudflare cache through the [Cloudflare cache](Cloudflare-cache) module, without waiting for the 30-second spacing between calls.

```sh
wp shouse cloudflare purge
```

Prints `Success: Cloudflare cache cleared.` or `Error: Cloudflare refused: <reason>`.

## `wp shouse omnibus`

Shows the [Omnibus price history](Omnibus-price-history).

```sh
wp shouse omnibus status [--format=<format>]
wp shouse omnibus history <id> [--format=<format>]
```

`status` starts with the date recording began, then lists every reduced product and variation with `id`, `name`, `price`, `regular`, `lowest` and `source`. `source` is `history` when the lowest price comes from recorded prices, `regular` when nothing was on record from before the current price so the regular price is shown, and `none` when there is no figure.

`history` lists the recorded prices of one product or variation (`<id>`) and the lowest price it shows. An unknown ID ends with `Error: No such product.`

## Related pages

- [Configuration constants](Configuration-constants)
- [Modules](Modules)
- [Deploy with git or CI](Deploy-with-git-or-CI)
