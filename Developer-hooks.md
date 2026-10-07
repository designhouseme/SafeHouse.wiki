This page is for developers who build themes, plugins or deployment tools around SafeHouse. SafeHouse has one public action, a few scheduled hooks, and a handful of names (form fields, error codes, CSS classes) that other code can rely on. It has no filters: its behaviour is set on the settings page and with [constants](Configuration-constants).

## Detect SafeHouse

```php
if ( defined( 'SHOUSE_VERSION' ) ) {
	// SafeHouse is active; SHOUSE_VERSION holds its version, for example '0.2.0'.
}
```

## `shouse_content_changed`

Fires when published content changes, with the addresses of the pages that changed. An empty array means anything may have changed. SafeHouse's [LiteSpeed page cache](LiteSpeed-page-cache) and [Cloudflare cache](Cloudflare-cache) modules clear their caches from this action.

```php
do_action( 'shouse_content_changed', string[] $urls );
```

| Parameter | Description |
|---|---|
| `$urls` | Absolute addresses of changed pages. `[]` means everything. |

Since 0.1.0. Fires even when no SafeHouse cache module runs, and in safe mode.

### When it fires

With `[]` (everything):

- a theme switch or a Customizer save
- a menu or widget change
- a SafeHouse settings save
- plugin, theme or WordPress updates, plugin activation and deactivation
- `do_action( 'litespeed_purge_all' )` from any plugin
- a published post being unpublished, trashed or deleted

With the post's addresses (home page, the post itself, its post type archive, the posts page for posts, and the archives of its public terms):

- a post of a viewable post type being published or updated while published
- an approved comment being added, edited or changing status
- a WooCommerce product or variation stock change (for a variation, the parent product's addresses)

### Clear your own cache layer

Listen to the action to clear a cache SafeHouse does not know about, such as Varnish or nginx:

```php
add_action( 'shouse_content_changed', function ( array $urls ) {
	if ( [] === $urls ) {
		my_cache_purge_all();
		return;
	}
	foreach ( $urls as $url ) {
		my_cache_purge_url( $url );
	}
} );
```

### Make SafeHouse clear its caches

Fire the action when your code changes something visitors see that SafeHouse does not watch, for example a term description or an option your theme prints:

```php
do_action( 'shouse_content_changed', [ home_url( '/pricing/' ) ] );
```

LiteSpeed page cache clears every page it cached, whatever addresses you pass. Cloudflare cache clears the addresses you pass, or everything for `[]` or more than 30 addresses.

## Scheduled hooks

| Hook | Schedule | SafeHouse runs |
|---|---|---|
| `shouse_hourly` | Hourly, first run 5 minutes after activation | Change alerts check, vulnerability data refresh |
| `shouse_daily` | Daily, first run 10 minutes after activation | Activity log, login record and Omnibus history clean-up; Plugin health check |
| `shouse_cloudflare_purge` | Once, 30 seconds after a Cloudflare purge had to wait | Sends the waiting purge |

Run them by hand with `wp cron event run shouse_hourly`. They rely on WP-Cron: with `DISABLE_WP_CRON`, make sure a system cron runs `wp cron event run --due-now`.

## Site Health test IDs

To remove a SafeHouse check from **Tools** → **Site Health**, unset its ID in the `site_status_tests` filter, under `direct`:

| ID | Check |
|---|---|
| `shouse_registration` | SafeHouse registration check |
| `shouse_login_limits` | SafeHouse login limits |
| `shouse_plugin_health` | SafeHouse plugin health |
| `shouse_vulnerabilities` | SafeHouse vulnerability alerts |
| `shouse_proxy` | SafeHouse and Cloudflare |
| `shouse_litespeed` | SafeHouse LiteSpeed page cache |
| `shouse_cloudflare` | SafeHouse Cloudflare cache |
| `shouse_object_cache` | SafeHouse object cache |

```php
add_filter( 'site_status_tests', function ( array $tests ) {
	unset( $tests['direct']['shouse_registration'] );
	return $tests;
}, 20 );
```

## Error codes

SafeHouse returns these `WP_Error` codes, which your code may meet in `authenticate`, REST responses or the installer:

| Code | From | Meaning |
|---|---|---|
| `shouse_locked` | [Login limits](Login-limits) | The visitor's address is locked out. On application password requests, HTTP status 429. |
| `shouse_paused` | Login limits | The account is paused for devices that never logged into it |
| `shouse_bots` | [Bot protection](Bot-protection) | The honeypot or Turnstile check failed. On the Store API, HTTP status 403. |
| `shouse_locked` | [Install lockdown](Install-lockdown) | A plugin or theme install was blocked |

[Hardening](Hardening)'s generic login error replaces only WordPress's "unknown user" and "wrong password" errors and never hides these.

## Forms and Bot protection

Bot protection adds its fields through the standard WordPress and WooCommerce form hooks. A custom form gets them only if it fires the same hooks:

| Form | Hooks |
|---|---|
| Login | `login_form`, `woocommerce_login_form`, or `wp_login_form()` |
| Registration | `register_form`, `woocommerce_register_form` |
| Lost password | `lostpassword_form`, `woocommerce_lostpassword_form` |
| Comments and reviews | `comment_form_after_fields` (through `comment_form()`) |
| Classic checkout | `woocommerce_review_order_before_submit` |

A registration, lost password or comment form that skips these hooks but submits to WordPress's own handlers is rejected while the honeypot is on, because the honeypot fields are missing.

| Field or header | Purpose |
|---|---|
| `shouse_url` | Honeypot trap field; must arrive empty |
| `shouse_proof` | Honeypot proof, filled in by SafeHouse's script on the first key press, tap or click in the form |
| `cf-turnstile-response` | The Turnstile token in forms |
| `X-SHouse-Turnstile` | The Turnstile token on Store API checkout requests (`POST /wc/store/v1/checkout`) |

A headless or mobile checkout that posts to the Store API must send a Turnstile token in `X-SHouse-Turnstile` while **Turnstile on checkout** is on, or it gets HTTP 403 with the code `shouse_bots`.

## Omnibus price line

The lowest-price line is printed after the price HTML as:

```html
<small class="shouse-omnibus" style="display:block">Lowest price in the 30 days before the reduction: …</small>
```

Style it in your theme with the `shouse-omnibus` class. The text is translatable in the `shouse` text domain, or set on the settings page. See [Omnibus price history](Omnibus-price-history).

## Related pages

- [Configuration constants](Configuration-constants)
- [Command line reference](Command-line-reference)
- [Development and releases](Development-and-releases)
