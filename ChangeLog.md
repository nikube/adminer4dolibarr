# CHANGELOG MODULE ADMINER4DOLIBARR FOR [DOLIBARR ERP CRM](https://www.dolibarr.org)

## 1.1

- Upgraded bundled Adminer from 6.3.1 to 6.3.2 (bug-fix release): boolean fields can be unchecked again in the editor, NULL no longer stored in inserted/imported geometries (MySQL), SRID of geometry columns displayed, editable and kept by Alter table (MySQL/MariaDB), PostgreSQL search on uuid/network columns and export of partitions fixed, the whole query can be copied from long SQL command messages. No wrapper change needed.
- `dmm.json`: compatibility declared for the 1.x versions.

## 1.0

- Upgraded bundled Adminer from 6.2.0 to 6.3.1. Security release: SQL injection through geometry column names (MySQL/MariaDB), HTML injection in the select page (GHSA-qjv8-pw8g-jw65, FULLTEXT index names), SQLite `file:` URIs (GHSA-5xfm-7vgj-3f39), passwords of created/altered users no longer stored in the SQL history. Also: search tables, schemas, privileges, variables... with Ctrl+K, HTTP 303 after POST, Adminer now requires PHP 5.4+.
- Adminer 6.3.1 uses a 128-bit string CSRF secret: the wrapper now keeps a secret of that format (it kept an integer, which Adminer 6.3.1 would regenerate on every request, i.e. "Invalid CSRF token" on every form). Sessions opened with an older module version are migrated transparently.
- `worker.js` and `logo.svg` are now served by the fast static path (before Dolibarr's bootstrap) like the other Adminer assets; removed the stale `logo.png` entry.

## 0.9

- FIXED "Invalid CSRF token" on the second submit from any page produced by a POST (Execute SQL twice, save a row then edit again...). Adminer re-opens the session after it has started streaming the page (SQL history); with Dolibarr's default session cache limiter PHP refused, wiped `$_SESSION`, and the forms of that page were rendered with an empty CSRF secret. The wrapper now sets `session.cache_limiter` to empty before Dolibarr starts the session, as standalone Adminer does.
- Upgraded bundled Adminer from 6.1.1 to 6.2.0 (SQL textarea keeps indentation, first error line marked, PostgreSQL/SQLite/MS SQL fixes). No wrapper change needed.

## 0.8

- Upgraded bundled Adminer from 6.1.0 to 6.1.1 (bug-fix release, incl. SQLite hardening GHSA-r9r5-j5q8-8c59). No wrapper change needed.

## 0.7

- FIXED "Invalid CSRF token" coming back very quickly: Adminer and Dolibarr both use `$_SESSION["token"]`. Any Dolibarr page opened meanwhile overwrote Adminer's secret, and the wrapper then drew a new random one, invalidating every Adminer form already displayed. Adminer's secret is now kept under a dedicated session key and restored on each request.
- Adminer now opens directly on the Dolibarr database instead of the "Select database" screen.
- Upgraded bundled Adminer from 6.0.2 to 6.1.0. No other wrapper change needed.

## 0.6

- Upgraded bundled Adminer from 6.0.0 to 6.0.2 (bug-fix releases). No wrapper change needed.

## 0.5

- Upgraded bundled Adminer from 5.4.2 to 6.0.0 (major Adminer release). The wrapper integration points (plugin system, auto-login session seeding, `?file=` asset serving, driver mapping) are unchanged in Adminer 6.
- Note: Adminer 6 additionally checks the `Sec-Fetch-Site` header on form submissions (must be same-origin), an extra CSRF hardening transparent for normal browser use.

## 0.4

- SECURITY: renamed the non-admin option `ADMINER4DOLIBARR_ALLOW_NON_ADMIN` to `ADMINER4DOLIBARR_GRANT_FULL_SQL_ACCESS_TO_NON_ADMIN` with an explicit DANGER warning, to make clear it grants full read/write/DROP access to the whole database. **Breaking:** re-enable the option after upgrade if you relied on it.
- Fixed PHP "Undefined array key" warning on first Adminer access (`$_SESSION["db"]...` checked with `empty()`)
- Mapped the Dolibarr database type to the matching Adminer driver (MySQL/MariaDB, PostgreSQL, SQLite) instead of hardcoding "server"
- Ensured the output buffer is flushed even when Adminer exits early (shutdown function). The Dolibarr DB connection is no longer explicitly closed: Adminer shares and closes the same mysqli link, so closing it again raised "mysqli object is already closed".
- Documented why Adminer reuses Dolibarr's PHP session (a separate session breaks Adminer's CSRF handshake → infinite redirect loop)
- FIXED infinite redirect loop / blank page in the browser (assets failing with NS_BINDING_ABORTED). Adminer calls session_regenerate_id() whenever $_POST["auth"] is set; the wrapper was re-injecting auth on *every* request, so the session id kept changing, the login never stuck, and the page redirected to itself forever. Auto-login now seeds Adminer's session state directly and never posts auth credentials to Adminer during normal page load.
- Serve Adminer's static `?file=` assets before bootstrapping Dolibarr, avoiding session locks and slow/aborted parallel browser asset requests.
- Removed leftover ModuleBuilder "MyObject" scaffolding (numbering models, document templates, specimen action) from the setup page and module descriptor
- Removed duplicated admin access check in setup page; minor descriptor cleanup (picto, duplicate editor_url)

## 0.3

- Upgraded Adminer from 5.4.1 to 5.4.2
- Fixed max_input_vars error by stripping Dolibarr parameters (menus, tokens, optioncss, etc.) before Adminer processes forms
- Added NOBROWSERNOTIF and NOIPCHECK defines to reduce Dolibarr overhead
- Removed unnecessary custom token functions (Adminer has its own CSRF protection)

## 0.1

Initial release
- Adminer 5.4.1 integration into Dolibarr
- Automatic authentication with Dolibarr database credentials
- Admin-only access by default
- Optional non-admin access configuration
- Full bilingual support (English & French)
- Simple About page with proper credits
