== Changelog ==

= UNRELEASED =

= 1.1.8.5 [2026-12-20] =
* Added the `{id}/browser_values` filter so a plugin can leave tokens and API keys out of the values sent to the settings page and returned by the settings route

= 2026-11-23 =
* Security: the settings REST route only saves options that a registered section uses
* Security: encrypted values now use a random IV and an HMAC; values saved in the old format are still read
* Added `Settings::set_encryption_keys()` so plugins can encrypt with site-specific keys
* Fixed `set_default_encryption_keys()` assigning `key_2` to the first key
* `set_encryption_keys()` accepts `previous` key pairs that are still tried when reading
* Added `Settings::get_decryption_failures()` to list encrypted values saved with keys the site no longer has
* Reading old-format values no longer risks returning garbage when the keys changed
* Docs: encryption keys, key rotation and the settings route's option check

= 1.1.8.3 [2026-11-23] =
* Bug fix

= 1.1.8.2 [2026-11-11] =

= 2026-11-07 =
* Inset the settings save notice so it has margin inside the settings card

= 2026-06-02 =
* Added `image_picker` field type — single-image selector combining a WP media library picker and a plain URL text input; stores a string URL


* Added `header_icon_width` page option to control the rendered width of the header icon
* Header icon now supports inline SVG strings passed directly in config
* Header icon now supports `data:` URI images
* Header description now renders HTML markup when the value contains HTML tags
* Select field: added `allow_custom` option that appends a "Custom…" choice and reveals a free-text input
* Select field: choices now accept an object (key/value pairs) in addition to an array

= 1.1.7 [2026-05-02] =
* Integrations field: added `custom_html` integration property to render arbitrary HTML below the description in the integration card
* Integrations field: added `modal_size` integration property (`small|medium|large|fill`) to open settings modal as a sized dialog instead of full-screen
* IntegrationModal: replaced Close/Save/Save & Close buttons with Cancel and Save & Close; Cancel reverts field changes made during the modal session
* IntegrationModal: pressing Escape or clicking the modal backdrop now triggers Cancel (reverts changes) instead of closing without reverting
* App: `onSave` is now forwarded to `block_manager` fields in addition to `integrations` fields
* Fixed bug in `process_setting_data` where a repeater field's `__type` was overwritten with the first sub-field's type when sub-fields were processed, causing repeater rows to be sanitized as plain groups (with `wp_kses_post` applied to every value including raw SVG); the parent's own registered type string is now preserved when the entry is promoted from a scalar to an array

= 1.1.6 [2026-04-15] =
* Cursor rules: require updating `wiki/` and `docs/` when adding or changing fields or framework behavior
* Added bundled developer documentation under `docs/` for Composer installs; migrated `.cursorrules` to `.cursor/rules/mtphr-settings.mdc`
* Field visibility: support multiple conditions via show/hide with operator (and|or) and conditions array; single-condition object format unchanged
* Added CloneWrapper — any field type can opt into clone/sort_clone/min_clone/max_clone/add_button props to render multiple bare inputs under one label
* Added Time field type (native browser time picker, value stored as HH:MM string)
* Added truthy and falsy comparison operators to fieldVisibility.js for boolean/numeric field conditions
* Added Toggles field type — renders a responsive grid of toggle controls stored as a single object value
* Added show_reset_button page option with Reset button in footer to restore defaults
* Added default_values to frontend settingVars for client-side default restoration
* Added Repeater field type with drag-and-drop reordering, add/remove rows, and configurable min/max limits
* Added section option show_tab_when_single to show the tab bar even when only one primary section exists
* Hide top-level tab bar when only one primary section exists (unless show_tab_when_single is set)
* Fixed sub-page sections not rendering due to incorrect parent_slug filtering in get_sections

= 1.1.5 [2026-02-28] =
* Added Notification field with support for success, error, warning, and info types

= 1.1.4 [2026-01-02] =
* Sanitization bug fix

= 1.1.3 [2025-12-31] =
* Added Date input
* Added Toggle input
* Added Options Matrix

= 1.1.2 [2025-12-21] =
* Added Selection input

= 1.1.1 [2025-12-14] =
* Added Ad field input

= 1.1.0 [2025-12-12] =
* Major reconfiguration of php files
* Added Integrations field and inputs
* Added Links inputs
* Field.js updates

= 1.0.10 [2025-12-11] =
* Added Ad field
* Field container updates

= 1.0.9 [2025-12-10] =
* Added sidebar functionality with configurable width and main content max-width
* Added header icon support for URLs, dashicons, and WordPress icons
* Added header description and version display
* Added HTML entity decoding for field labels
* UI layout improvements with new container structure

= 1.0.8 [2025-08-22] =
* Checkboxes field update to allow basic array choices
* Multilevel sanitize value updates

= 1.0.7 [2025-08-14] =
* Added init_tab attribute to tabs field
* Modified encryption functionality to not encrypt empty strings
* Button notification updates

= 1.0.6 [2025-07-24] =
* Top level settings page bug fix

= 1.0.5 [2025-07-21] =
* Field style updates
* Top level settings page updates

= 1.0.4 [2025-07-06] =
* Conditional field updates

= 1.0.3 [2025-07-04] =
* EddLicenseInput.js bug fixes

= 1.0.2 [2025-04-12] =
* Moved mtphr_settings_initialize_settings to init

= 1.0.1 [2025-04-02] =
* Added checks to ensure init_settings and init_fields only fire once
