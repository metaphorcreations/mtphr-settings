# Mtphr Settings — framework reference

PHP entry: load `index.php` (or your packaged path). The main class is `Ditty\ProX\Settings` in this tree; **consumers typically change the namespace** in their copy or build step to match the host plugin.

## Namespace, instance ID, and hooks

- The library is a **singleton**: `Settings::instance()`.
- **Settings UI id** (used in REST routes, script handles, and hook prefixes): `get_id()` returns `{namespaceIdentifier}Settings`, where `namespaceIdentifier` is the PHP namespace with backslashes removed (e.g. `MyVendor\MyPlugin` → `MyVendorMyPluginSettings`).
- Initialization runs on `init` and `rest_api_init` (priority 20). It fires these **actions once** each:
  - `{get_id()}/init_settings` — register admin pages, sections, defaults, sanitize/encryption maps, sidebars.
  - `{get_id()}/init_fields` — register fields (after sections exist).

Example hook names for namespace `MyVendor\MyPlugin`:

- `MyVendorMyPluginSettings/init_settings`
- `MyVendorMyPluginSettings/init_fields`

Custom fields can enqueue into the registry script using:

- `{get_id()}/enqueue_fields` — passes the script handle for the component registry build.

Values sent to the browser (the settings page's localized values and the `settings` route's response) pass through a filter, so secrets the page doesn't need to show can be left out:

- `{get_id()}/browser_values` — `( array $values, string $option )`, return the values to send. A key left out is never written back: the page only sends the keys of fields that changed. Don't remove keys of registered fields.

## Registration order

1. Load the library (so hooks can be added).
2. On `{get_id()}/init_settings`: call `Settings::admin_page()`, then `Settings::section()` for each tab/section, plus `Settings::default_values()`, `Settings::sanitize_settings()`, `Settings::encryption_settings()`, `Settings::sidebar()` as needed.
3. On `{get_id()}/init_fields`: call `Settings::fields()` per section (or rely on `add_field` behavior via `fields()` batch API).

Sections must exist **before** fields that reference them. Fields resolve `option` from the section when omitted.

## Static API (PHP)

| Method | Purpose |
| ------ | ------- |
| `Settings::admin_page( $data )` | Register top-level menu or submenu screen. |
| `Settings::section( $data )` | Register a section (tab/primary group) tied to a `menu_slug` and option key. |
| `Settings::fields( $data )` | Batch-add fields for one section: `$data` must include `section` and `fields` (array of field configs). |
| `Settings::sidebar( $data )` | Sidebar items and optional `width`, `main_max_width`. |
| `Settings::default_values( $option, $values )` | Default option array for `get_option`. |
| `Settings::sanitize_settings( $option, $map )` | Per-field sanitizers (callable names). |
| `Settings::encryption_settings( $option, $map )` | Which keys are encrypted at rest. |
| `Settings::set_encryption_keys( $keys )` | Default encryption keys (`key_1`, `key_2`, optional `previous` pairs). Call before `encryption_settings()`. See [Encryption](#encryption). |
| `Settings::get_decryption_failures( $option )` | Encrypted keys in `$option` that couldn't be read because they were saved with keys the site no longer has. |
| `Settings::get_value( $option, $key = false )` | Read saved values (with decrypt + defaults). |
| `Settings::set_value( $option, $key, $value )` | Persist values (supports array batch as second arg — see source). |

## Admin pages: top-level and subpages

`add_admin_page` / `Settings::admin_page()` **requires**: `page_title`, `menu_title`, `capability`, `menu_slug`.

- **Top-level menu:** omit `parent_slug`. Optional: `icon`, `position`, `header_icon`, `header_description`, `header_version`, `show_reset_button`, etc.
- **Subpage:** set `parent_slug` to the parent menu slug. Optional `position` for submenu order.

Each registered page renders the React root `#mtphr-settings-app` with `data-id` equal to `get_id()`.

## Sections

`Settings::section()` **requires**: `id`, `slug`, `menu_slug` (must match the admin page you register).

Common keys:

- `label` — tab/section label (generated from `id` if omitted).
- `option` — WordPress option name storing values for fields in this section (required in practice for saving; often one option per plugin).
- `order` — sort order (default 10).
- `type` — e.g. `primary` for top-level tabs.
- `parent_slug` — for nested section hierarchies when applicable.
- `show_tab_when_single` — if true, show the tab bar even when there is only one primary section.

Sections are filtered per page by matching `menu_slug` when building the UI.

## Fields

Use `Settings::fields([ 'section' => 'section_id', 'fields' => [ ... ] ])`.

Each field should include:

- `id`, `type` (React component key — see [field-types.md](field-types.md)), `label` as needed.
- `section` is set automatically from the batch wrapper; you may still include `option` or omit it to inherit from the section.

Optional/common:

- `order`, `help`, `default`, `show` / `hide` (conditional visibility; supports advanced condition arrays in recent versions).
- `encrypt` / `noupdate` — handled in PHP when processing settings metadata.

## Extending another plugin’s settings

Because there is a **single singleton** per class namespace, “extend” behavior is:

1. Use the **same PHP namespace** as the host integration **only if** you are in the same compiled package (usually you are not).
2. In practice, **the host plugin** should expose hooks on `{get_id()}/init_settings` and `{get_id()}/init_fields` so add-on code can call `Settings::section()` / `Settings::fields()` with **new** section ids and field ids, using the same `menu_slug` / `option` as the host. Avoid duplicate section `id` values (they must be unique globally in the library).

If your add-on uses a different namespace, it is a **separate** `Settings` instance — not the same admin app. Coordinate via the host’s hooks and APIs.

## Encryption

Values listed in `encryption_settings()` (or fields with `'encrypt' => true`) are encrypted with AES-256-CBC, a random IV and an HMAC-SHA256, and stored as `mse2:` followed by base64. Values saved by earlier versions (a fixed IV, no prefix) are still read; each option is re-saved in the new format the next time it is updated.

By default every plugin uses the same built-in keys, which only obfuscates the data. Give the framework keys unique to the site, for example derived from its salts:

```php
$secret = wp_salt( 'auth' ) . wp_salt( 'secure_auth' );
Settings::set_encryption_keys( [
    'key_1' => hash_hmac( 'sha256', 'my-plugin-1', $secret ),
    'key_2' => hash_hmac( 'sha256', 'my-plugin-2', $secret ),
] );
Settings::encryption_settings( 'my_plugin_settings', [ 'api_key' => true ] );
```

- Call it on `{get_id()}/init_settings`, **before** `encryption_settings()` and before fields are registered, because each encrypted key records the keys in effect when it is registered.
- Values saved with the built-in keys keep working after you switch: reading tries the current keys, then any `previous` pairs, then the built-in keys (old format only).
- To move to new keys without losing values, pass the old pair under `previous`: `[ 'key_1' => …, 'key_2' => …, 'previous' => [ [ 'key_1' => …, 'key_2' => … ] ] ]`.
- A value saved with keys that are no longer current or previous (for example after the site's salts changed) reads as `''`. `Settings::get_decryption_failures( $option )` lists those keys so the plugin can tell the site owner to re-enter them. Saving the option again clears the list.
- Older framework versions can't read the new format, so rolling a plugin back to one means re-entering encrypted values.

## REST and scripts

- REST base: `{get_id()}/v1` (see `register_rest_route` in `index.php`).
- The `settings` route saves only options that a registered section uses (`Settings::section()`'s `option`); other option names in the request are ignored.
- Admin enqueue runs only on screens registered in `admin_pages` for the current screen id.

For deeper UI behavior of each field type, see the wiki `wiki/Field-Types-*` pages and [field-types.md](field-types.md).
