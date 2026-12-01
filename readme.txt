=== HgE: Shipping Zones for FAN Courier Romania ===
Contributors: hge321
Donate link: https://www.linkedin.com/in/hurubarugeorgesemanuel/
Tags: shipping zones, romania, fan courier, woocommerce, awb
Requires at least: 5.0
Tested up to: 7.1
Requires PHP: 8.1
Stable tag: 1.0.13
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Standard FAN Courier integration for WooCommerce with automatic AWB generation, PDF labels, real-time tracking, and dynamic shipping rates.

== Description ==

**HgE: Shipping Zones for FAN Courier Romania** is a professional WordPress plugin that provides seamless integration between WooCommerce and FAN Courier shipping services in Romania. Generate AWB labels automatically, calculate shipping costs in real-time, and track packages directly from your WordPress admin.

= Key Features =

* **Automatic AWB Generation** - Create shipping labels with one click or automatically when orders reach "Processing" status
* **Real-time Shipping Rates** - Calculate accurate shipping costs based on destination, weight, and package dimensions
* **PDF Label Download** - Download A4 format shipping labels ready for printing
* **Package Tracking** - Automatic status synchronization with FAN Courier tracking system
* **Bulk Operations** - Generate AWBs for multiple orders at once
* **Cash on Delivery (COD)** - Full support for COD payments with bank account integration
* **Flexible Pricing** - Choose between dynamic API pricing or fixed rates for different regions
* **WooCommerce Shipping Zones** - Complete integration with WooCommerce shipping zones system
* **Order Management** - Manage AWBs directly from order edit page with action buttons
* **Health Check Dashboard** - Diagnostic tools to monitor API connectivity and system health
* **HPOS Compatible** - Full support for WooCommerce High-Performance Order Storage (HPOS)
* **Action Scheduler** - Asynchronous task processing for better performance on high-traffic sites
* **Detailed Logging** - Debug mode with comprehensive logs for troubleshooting

= Shipping Methods Included =

* **FAN Courier Standard** - Classic home/office delivery service

= Perfect For =

* Online stores shipping within Romania
* E-commerce businesses using COD payment method
* WooCommerce shops requiring automatic AWB generation
* Businesses needing real-time shipping cost calculation
* Multi-vendor marketplaces using FAN Courier services

= Technical Features =

* REST API integration with FAN Courier eCommerce platform
* JWT authentication with automatic token refresh
* Rate limiting and retry logic for API stability
* Idempotency keys to prevent duplicate AWB generation
* Transient-based locking mechanism for concurrent operations
* Complete AJAX support for seamless admin experience
* WordPress coding standards compliant
* Security hardened with nonce verification and capability checks

= Requirements =

* WordPress 5.0 or higher
* WooCommerce 3.0 or higher
* PHP 8.1 or higher
* MySQL 5.6 or higher
* Active FAN Courier account with API credentials
* SSL certificate recommended for secure API communication

= Language Support =

* Romanian (primary)
* English (interface elements)

= Developer Friendly =

* Clean, well-documented code
* WordPress hooks and filters
* Action Scheduler integration
* Extensible architecture
* PSR-compliant coding style

== Installation ==

= Automatic Installation =

1. Log in to your WordPress admin panel
2. Navigate to **Plugins > Add New**
3. Search for "FAN Courier Shipping Zones for Romania"
4. Click **Install Now** and then **Activate**
5. Go to **WooCommerce > Settings > Fan Courier** to configure

= Manual Installation =

1. Download the plugin ZIP file
2. Log in to WordPress admin panel
3. Navigate to **Plugins > Add New > Upload Plugin**
4. Choose the downloaded ZIP file and click **Install Now**
5. Click **Activate Plugin**
6. Go to **WooCommerce > Settings > Fan Courier** to configure

= Configuration Steps =

1. **Get API Credentials**
   * Log in to FAN Courier selfAWB platform
   * Obtain your Username, Password, and Client ID

2. **Configure Plugin Settings**
   * Navigate to **WooCommerce > Settings > Fan Courier**
   * Enter your FAN Courier credentials (Username, Password, Client ID)
   * Configure sender information (auto-populated from WooCommerce settings)
   * Set COD options if using Cash on Delivery
   * Choose between dynamic or fixed shipping rates

3. **Add Shipping Method to Zones**
   * Go to **WooCommerce > Settings > Shipping > Shipping Zones**
   * Select your shipping zone or create a new one
   * Click **Add shipping method**
   * Select **Fan Courier Standard** from the dropdown
   * Configure method settings (title, pricing, free shipping threshold)

4. **Test Configuration**
   * Navigate to **WooCommerce > Fan Courier Healthcheck**
   * Click **Ping API** to test connectivity
   * Click **Test API Credentials** to verify authentication
   * Review environment information and settings

5. **Start Processing Orders**
   * Process orders normally through WooCommerce
   * Generate AWBs from order edit page or automatically
   * Download PDF labels and track shipments

== Frequently Asked Questions ==

= Do I need a FAN Courier account? =

Yes, you need an active FAN Courier Romania business account with API access credentials. Contact FAN Courier Romania to set up your account.

= What are the API credentials I need? =

You need three credentials:
* **Username** - Your selfAWB platform username
* **Password** - Your selfAWB platform password
* **Client ID** - Your FAN Courier client identification code

= Can I generate AWBs automatically? =

Yes. Only in the Pro version of this plugin you can choose multiple Order Statuses in order to generate AWBs automatically

= Does the plugin support Cash on Delivery (COD)? =

Yes, the plugin fully supports COD with options to:
* Include/exclude shipping costs in COD amount
* Specify bank account IBAN for COD collection. The FAN Courier API doesn't allow us to pass the account IBAN for COD collection. You need to ask FAN Courier to set this at account level if it is different from the account in your contract
* Choose document type (Invoice or Receipt)
* Configure COD payment at destination

= How are shipping costs calculated? =

You can choose between:
* **Dynamic Pricing** - Real-time calculation via the FAN Courier API based on destination, weight, and the dimensions you set on the product itself. Without weight and dimensions, no delivery option will be available for your clients in the Cart
* **Fixed Pricing** - Set your own rates for Bucharest/Ilfov and rest of country

= Can I offer free shipping? =

Yes. In **WooCommerce > Settings > Shipping**, in the Shipping Methods, you have a new method available: Fan Courier – Standard, where you can configure a minimum order value for free shipping.

= What happens if AWB generation fails? =

The plugin includes:
* Automatic retry mechanism with exponential backoff
* Detailed error logging for troubleshooting
* Manual retry option from order page
* Idempotency protection to prevent duplicates

= Can I delete an AWB after creation? =

No, you can’t delete an AWB from the order page. You can delete it from the SelfAWB platform on the date it was created. After you delete it, the old AWB is removed from the order page and you can generate a new one.

= Is the plugin compatible with HPOS? =

Yes, the plugin is fully compatible with WooCommerce High-Performance Order Storage (HPOS).

= Does it work on multisite? =

The plugin is designed for single-site installations. Multisite compatibility has not been tested.

= Where can I see debug logs? =

Enable "Debug log" in plugin settings, then view logs at:
**WooCommerce > Status > Logs** and select source `woo-fancourier`

= Can I use this with other shipping plugins? =

Yes, FAN Courier Shipping Zones for Romania works alongside other WooCommerce shipping plugins.

= What if I have multiple sender locations? =

Currently, the plugin supports a single sender location configured in settings. Future versions may support multiple locations.

= Is there support for locker delivery? =

Currently, only Standard home/office delivery is supported. All other FAN Courier services such as Red Code, White Products, Locker, and Collect Point delivery will be available in the Pro version of this plugin.

== Screenshots ==

1. Plugin settings page with API configuration and sender information
2. Shipping method configuration in WooCommerce shipping zones
3. Order edit page with AWB generation buttons and tracking info
4. Health Check dashboard with diagnostic tools and system information
5. Bulk AWB generation from orders list
6. AWB history and tracking status in order details

== Changelog ==
= 1.0.13 - 2026-12-01 =
**Major release: tariff calculation rebuilt against the official current FAN Courier API.**

The eCommerce tariff endpoints (`ecommerce.fancourier.ro/get-tariff` and `/get-tariff-new`) the plugin used through 1.0.12 returned HTTP 500 "Server Error" for this plugin's requests on the test installs. The official FC Postman documentation (RO_FANCourier_API_130825) lists `api.fancourier.ro/reports/awb/internal-tariff` as the only supported tariff endpoint. This release rebuilds the entire tariff path on that endpoint, fixes the secondary failure modes the broken tariff exposed (Curier disappearing from the cart, Bucharest sectors rejected, sub-kg weights rejected, silent service-map drift), and adds explicit credential validation so a wrong username/password is surfaced immediately instead of at the first AWB generation.

**Tariff calculation — endpoint migration**

* `get_tariff()` rewritten to call `https://api.fancourier.ro/reports/awb/internal-tariff` and parse FC's `{status, data:{total, costNoVAT, vat, weightCost, extraKmCost, ...}}` payload. Uses the existing `/login` Bearer token (the same one already issued for AWB generation, accessed via `get_old_api_token()`). The `hgezlpfcr_client` (Client ID) setting is now REQUIRED for dynamic pricing — `get_tariff()` returns a clean `WP_Error('hgezlpfcr_missing_client_id', ...)` when it is empty, and the shipping method falls back to fixed pricing in that case. FC service names are passed as strings (`Standard`, `FANbox`, `Cont Colector`, `RedCode`, `Express Loco`, `Collect Point OMV`, `Collect Point PayPoint`, `Produse Albe`, `Export`) instead of numeric `serviceTypeId`. The cache wrapper `get_tariff_with_availability_cached()` was simplified from a 2-step `check_service` + `get_tariff` pattern (which was burning 6 retries against dead endpoints) to a single call to the new endpoint — service unavailable for a destination is now signalled by FC's own HTTP 4xx rather than by a separate availability check. `get_tariff_new()` is preserved as a thin `@deprecated` shim that forwards to `get_tariff()` for any third-party caller. `check_service()` is kept unchanged for backward compatibility but is no longer called by the wrapper.

* **ext-curl is required for the new endpoint.** FC's reports endpoint accepts ONLY HTTP GET with a JSON body in the request (FC's Laravel router responds with `HTTP 405 "Supported methods: GET, HEAD."` to any other verb — verified empirically). WordPress's `wp_remote_*` family cannot send that combination: a string body with method=GET fatals in `WpOrg\Requests\Transport\Curl::format_get()`; an array body silently drops with no response; POST is rejected by FC with 405. The endpoint call uses `curl_init` + `CURLOPT_CUSTOMREQUEST='GET'` + `CURLOPT_POSTFIELDS=$json` directly. This is the same transport WP itself uses under the hood — we just retain manual control of the verb + body combination. The block is gated by `function_exists('curl_init')` (clean `WP_Error` if missing) and wrapped in a `\Throwable` try/catch so any internal cURL surprise surfaces as a logged error instead of an aborted cart calculation. The corresponding `WordPress.WP.AlternativeFunctions.curl_*` Plugin Check warnings are suppressed inline with an explanatory comment block.

* Service ID/name maps in `check_service()` and in the ID-to-name fallback of `get_tariff()` now follow FAN Courier's `/reports/services` list (API documentation 13.08.2025): 1 Standard, 2 RedCode, 4 Cont Colector, 5/6/7 Express Loco 2H/4H/6H, 8 Export, 13 Express Loco 1H, 19 CollectPoint, 21 Produse Albe, 23-26 Transport Marfa, 27 FANbox, plus the "-Cont Colector" variants (9, 18, 20, 22, 24, 26, 28) spelled exactly as a live `/reports/services` read returns them. Older names ("Express Loco", "Collect Point PayPoint/OMV", "FANbox COD") are kept as aliases so existing integrations keep working. The plugin itself only sends "Standard" and "Cont Colector".

* `get_tariff()` returns `WP_Error('hgezlpfcr_missing_destination', ...)` early when county or locality are empty strings — protects callers like the PRO FANBox cookie-derived path from burning the full retry budget waiting for FC's HTTP 422 "Perechea judet-localitate introdusa este incorecta".

**Curier shipping in cart/checkout**

* Removed the redundant FC API check inside `is_available()`. Prior to 1.0.13 this method was calling `check_service()` directly with the raw 2-letter WC state code ("B", "CJ", etc.) and the raw locality ("Sector 5"), bypassing the new county-name mapping and cache wrapper. On any FC API hiccup (HTTP 422 invalid pair, 500 server error, timeout) it returned `false` and the Curier shipping option simply disappeared from the cart/checkout list. `is_available()` now only verifies the parent availability + credential presence; the real tariff lookup happens once, through the cached wrapper, inside `calculate_shipping()`, and falls back to the configured fixed cost on any error. Matches FC Pro's lighter `is_available()` pattern.

* County code mapping (`$county_map` + `get_county_name()` helper on the shipping method). WooCommerce stores Romanian counties as 2-letter state codes (B, CJ, IS, ...) but FC's API expects the full Romanian name without diacritics (Bucuresti, Cluj, Iasi, ...). Sending the raw code returned HTTP 422 and the method was marked unavailable. The map mirrors `HGEZLPFCR_Pro_Shipping_Base::$county_map` for cross-plugin consistency.

* Bucharest sector normalisation (`normalize_bucharest_locality()` helper). WooCommerce stores Bucharest sectors as the city/locality field ("Sector 1".."Sector 6"), but FC expects locality="Bucuresti" for all six sectors — the sector is part of the address line, not the locality. The helper collapses "Sector N" → "Bucuresti" ONLY when the county is already Bucuresti; no effect on other counties or on real locker locations selected from the FANBox map. The order record keeps the original sector value; only the value sent to FC is normalised.

* `calculate_package_weight()` rewritten to match the official FC plugin pattern: skip virtual products, normalise to kg via `wc_get_weight()` (handles stores configured in g / lb / oz that previously sent the raw number to FC), round to integer with a 1 kg floor. FC's API rejects sub-kg float weights with a generic HTTP 500 instead of a structured 4xx — the float weight was a major contributor to the "Curier disappeared" symptom before the endpoint migration.

**Credential validation + admin notice**

* New `verify_old_api_credentials()` method does a real `/login` round-trip against `api.fancourier.ro/login` and reports `valid` / `invalid` / `unknown`. Wired into `update_option_hgezlpfcr_user`, `update_option_hgezlpfcr_pass`, and (new) `add_option_hgezlpfcr_user/pass` so the first-ever save also gets validated. The verdict is persisted to options; a one-shot success/error banner appears right above the Settings form after Save; a persistent admin notice keeps reminding administrators until credentials are fixed. Both cached auth tokens (Old API + eCommerce API) are wiped on every credential change so the new values are exercised immediately on the next request. Prior to 1.0.13, the plugin silently accepted whatever the admin typed and only discovered the wrong value at the first AWB generation attempt — the eCommerce API uses domain-based auth so tariff queries kept working and masked the broken state.

**Silent bug fixes uncovered along the way**

* `post_form()` non-array JSON decode (Pre-1.0.13 silent bug, surfaced once county mapping made `/check-service` actually reach FC). The endpoint returns the bare text "1" (available) or "0" (not available) — but "1" is a syntactically valid JSON literal that `json_decode()` resolves to the integer 1. The success branch returned that integer directly to callers, which then ran `isset($response['available'])` on it and got `false` — so every destination was marked unavailable even on a 200 OK. Any non-array decode is now wrapped to `['raw' => $raw, 'available' => $raw == '1']`.

**PRO compatibility**

* `HGEZLPFCR_Pro_API::get_tariff()` and `get_tariff_with_availability()` delegate to Standard's `HGEZLPFCR_API_Client::get_tariff()` via `array_merge($params, ['service' => $service_name])`, so the PRO services (FANBox, Express Loco, RedCode, Collect Point OMV / PayPoint, Produse Albe) all get the new endpoint automatically without PRO needing its own transport code. PRO keeps ownership of the service-name strings.

**AWB safety and data fixes**

* Downloading the AWB PDF no longer removes the AWB from the order when FAN Courier returns an error (5xx, 4xx such as a wrong Client ID, timeout, authentication). Only an HTTP 404 does, and then only through the same path as the status sync: 2-hour grace period, a fresh borderou check, and an AWB history entry. Previously such an error could lead to a second, billed AWB.
* AWB creation is no longer resent automatically after a timeout or a 5xx answer (FAN may already have created the shipment). 401 (token refresh) and 429 are still retried. Such an order is marked as uncertain: automatic AWB generation on status change skips it, manual generation still works (check SelfAWB first); a successful generation clears the mark.
* The daily borderou (used to verify that an AWB still exists) is now read page by page until FAN's `total` is reached. An incomplete or malformed list returns an error (the AWB is kept) instead of reporting the AWB as missing.
* Tracking: the status is read from the event `name` field returned by FAN Courier (it was never shown before).
* Dynamic pricing: when the FAN Courier tariff cannot be calculated and no fixed cost is set (0, the default), the method is not offered instead of being shown as free shipping — same as 1.0.12, which hid the method when the API check failed. The fixed costs are documented as the fallback.
* The tariff at checkout uses the same declared value as the AWB (0, no insurance), so the price shown matches the billed shipment; the tariff cache key includes it.
* The AWB `bank` field is derived from the configured IBAN (a UniCredit IBAN still sends "Unicredit Bank SA", as before) instead of being hard-coded; filter `hgezlpfcr_awb_bank_name`.
* HealthCheck "credentials" test now checks the username/password used for AWBs (`api.fancourier.ro/login`).
* HealthCheck: new "Show FAN Courier services" button lists the services available on your FAN Courier account (read-only, `/reports/services`).

**Log noise reduction**

* "FC_Healthcheck initialized" demoted from Info to Debug — WP Heartbeat + admin-page background AJAX caused it to fire ~10×/sec on busy sites. Still available when debug mode is enabled in plugin settings. (FcRapid1923-48q)
* "Building payload for order" emitted exactly once per AWB generation. The caller in `create_awb_for_order()` had a stray log call that fired immediately before `build_payload_from_order()` logged the same message; the caller-side log is gone. (FcRapid1923-mn4)

= 1.0.12 - 2026-03-02 =
* New: "Restaurează AWB" button in order metabox — when an AWB was deleted from the order but still exists in FAN Courier SelfAWB, admins can restore it with one click
* New: AWB restoration verifies existence in FAN Courier borderou before restoring, preventing restoration of truly deleted AWBs
* New: "AWB Restaurat" history entry with precise timestamp for audit trail
* Improved: Grace period now protects both generated and restored AWBs from automatic deletion (2-hour window)
* Improved: All history scans (metabox, order list columns, AJAX handlers) recognize "AWB Restaurat" as a valid active AWB state

= 1.0.11 - 2026-03-02 =
* Fixed: Grace period now uses precise microtime() timestamp from AWB history instead of date-only META_AWB_DATE (which resolved to midnight and always exceeded the 2-hour window)
* Fixed: force_delete_awb_from_order() now uses the actual AWB generation date when checking the borderou, preventing false deletions of AWBs generated on previous days
* Fixed: Async AWB restoration no longer triggers for orders that have no "AWB Generat" entry in history, eliminating unnecessary log spam and Action Scheduler tasks
* Fixed: Fatal error when class-hgezlpfcr-integrity.php is missing — integrity class loading is now conditional with file_exists() checks

= 1.0.10 - 2026-02-27 =
* Fixed: Freshly generated AWBs were incorrectly deleted when not yet visible in the FAN Courier Borderou (race condition)
* New: 2-hour grace period — AWBs generated within the last 2 hours are protected from Borderou-based deletion
* Fixed: Metabox auto-cleanup no longer deletes a newly regenerated AWB based on a stale "AWB Șters" history entry from the previous AWB
* Improved: Sync verification now shows informative "grace period" message instead of deleting recent AWBs

= 1.0.9 - 2026-02-21 =
* Security: Added file integrity monitoring system (SHA-256 hash verification)
* New: Hourly WP-Cron check detects modified, deleted, or suspicious files in plugin directory
* New: Admin email alerts and persistent dashboard warning on integrity check failure
* New: Automatic hash regeneration on plugin updates (WordPress upgrader, FTP, or version change)
* New: Detection of unexpected PHP files that may indicate compromise

= 1.0.8 - 2026-02-19 =
* Security: Enabled SSL certificate verification on all eCommerce API calls (`post_form()` and `generate_auth_token()`)
* Previously `sslverify` was set to `false` for `ecommerce.fancourier.ro` endpoints; now consistently `true` across all API methods
* Performance: Optimized `check_awb_exists()` — borderou responses are now cached per date (5 min transient), reducing API calls from up to 4 per check to at most 1
* Performance: Multiple AWB existence checks for the same date now use a single cached API call with O(1) lookup instead of iterating all entries
* Performance: Removed excessive per-entry debug logging from borderou checks

= 1.0.7 - 2026-02-06 =
* Fixed: Meta boxes not displaying on HPOS order edit pages
* Fixed: JavaScript not loading on HPOS order screens (Generate AWB, Verify AWB, Download PDF buttons)
* Added: HPOS-compatible helper methods `get_order_from_post_or_order()` and `get_order_id_from_post_or_order()`
* Added: Robust screen detection for both legacy (`shop_order`) and HPOS (`woocommerce_page_wc-orders`) screens
* Improved: `enqueue_admin_scripts()` now correctly loads scripts on HPOS order edit pages
* Improved: All meta box render callbacks now handle both `WP_Post` (legacy) and `WC_Order` (HPOS) objects
* Improved: Meta box registration uses multiple hooks for maximum compatibility
* Improved: Added debug logging for meta box registration and script enqueuing
* Compatibility: Full HPOS support for all order page functionality (AWB generation, verification, PDF download)

= 1.0.6 - 2026-01-27 =
* Added: Formal HPOS (High-Performance Order Storage) compatibility declaration
* Fixed: AWB history not saving correctly when HPOS is enabled
* Fixed: Order meta data caching issues with HPOS
* Improved: `log_awb_action()` now clears order cache before reading to ensure fresh data
* Improved: All AWB read operations use helper functions for legacy meta key compatibility
* Compatibility: Tested with WooCommerce 9.7 HPOS mode

= 1.0.5 - 2025-12-07 =
* Enhanced: Logger class now supports all PSR-3 log levels (emergency, alert, critical, error, warning, notice, info, debug)
* Added: New logging methods - `warning()`, `critical()`, `alert()`, `emergency()`, `notice()`, `debug()`, `info()`
* Improved: Centralized sensitive data sanitization in Logger (passwords, API keys, tokens, secrets)
* Improved: `warning()` and `error()` levels are always logged regardless of debug setting
* Code Quality: Better code organization with private helper methods in Logger class
* Documentation: Added comprehensive PHPDoc comments to Logger class

= 1.0.4 - 2025-12-07 =
* Code Quality: Standardized all meta keys to use `_hgezlpfcr_` prefix
* Backward Compatibility: Added fallback reading for legacy `_fc_` meta keys
* Added: Helper methods `get_awb_number()`, `get_awb_status()`, `get_awb_history()`, `get_awb_date()` with dual-key support
* Added: Transient constants for AWB locks and cache with proper prefixing
* Improved: Healthcheck cleans both new and legacy lock transients
* Security: All new orders use standardized prefixed keys

= 1.0.3 - 2024-10-22 =
* More detailed logging for debugging through comprehensive error handling
* Full synchronization between Standard and PRO plugin
* Romanian translation

= 1.0.2 - 2024-10-18 =
* Security: Fixed XSS vulnerability in cookie handling
* Security: Improved SQL query sanitization in lock cleanup
* Security: Enhanced data validation for all user inputs
* Removed: FANBox locker delivery functionality (Standard delivery only)
* Fixed: Debug mode forced to disabled in production
* Improved: Better error handling for API timeouts
* Improved: Enhanced logging with sensitive data masking
* Updated: WordPress 6.7 compatibility tested
* Updated: WooCommerce 9.7 compatibility tested

= 1.0.1 - 2024-09-15 =
* Added: Automatic AWB generation on order status change
* Added: Action Scheduler integration for async operations
* Added: Health Check dashboard with diagnostic tools
* Added: AWB deletion verification with FAN Courier API
* Improved: Retry logic with exponential backoff
* Improved: Better error messages and logging
* Fixed: Timezone issues with AWB generation date
* Fixed: Meta data persistence in HPOS mode

= 1.0.0 - 2024-08-01 =
* Initial release
* FAN Courier Standard shipping method
* Automatic AWB generation
* PDF label download
* Real-time tracking synchronization
* Dynamic and fixed shipping rates
* COD support with bank account integration
* WooCommerce Shipping Zones integration
* AJAX-powered admin interface
* Comprehensive logging system

== Upgrade Notice ==

= 1.0.13 =
Shipping rates now come from FAN Courier's official tariff endpoint (requires the Client ID and the PHP cURL extension). Important AWB safety fixes (no AWB removal on generic errors, no automatic resend of AWB creation, paginated borderou) and tracking status. If you rely on dynamic pricing, set the fixed costs as a fallback: with 0 the method is hidden when FAN Courier cannot be reached.

= 1.0.11 =
Fix: AWB deletion now checks the correct borderou date, prevents unnecessary async restoration spam, and no longer crashes when integrity class is missing. Recommended for all installations.

= 1.0.10 =
Bug fix: prevents freshly generated AWBs from being incorrectly deleted when not yet visible in FAN Courier Borderou. Adds 2-hour grace period and fixes metabox auto-cleanup race condition. Recommended for all installations.

= 1.0.9 =
Security enhancement: file integrity monitoring with SHA-256 hashes. Detects unauthorized file modifications, unexpected PHP files, and sends email alerts. Recommended for all installations.

= 1.0.7 =
Critical HPOS fix for order edit page. Meta boxes and AWB action buttons (Generate, Verify, Download PDF) now work correctly on WooCommerce HPOS order screens. Required update for stores using HPOS.

= 1.0.6 =
Critical HPOS compatibility fix. If you're using WooCommerce with HPOS enabled, this update ensures AWB history saves correctly. Required for HgE PRO plugin v2.0.8+.

= 1.0.5 =
Logger enhancement with PSR-3 compatible log levels. Enables better debugging and monitoring. Fully backward compatible.

= 1.0.4 =
Code quality update with standardized meta key prefixes. Backward compatible - existing orders with legacy `_fc_` meta keys will continue to work.

= 1.0.2 =
Important security update. Please update immediately. This version fixes XSS and SQL injection vulnerabilities. FANBox functionality has been removed - plugin now supports Standard delivery only.

= 1.0.1 =
Recommended update with improved AWB management, automatic generation, and diagnostic tools.

= 1.0.0 =
First stable release.

== Additional Information ==

= Credits =

* Developed by Hurubaru George Emanuel
* FAN Courier API integration
* Built for the Romanian e-commerce community

= Support =

For support requests, please use the WordPress.org support forum for this plugin.

= Privacy Policy =

This plugin:
* Sends order data (customer name, address, phone, order value) to FAN Courier API for AWB generation
* Stores API credentials securely in WordPress database
* Does not collect or transmit data to third parties except FAN Courier
* Logs IP addresses for security purposes (can be disabled)
* Does not use cookies on the frontend

= External Services =

This plugin relies on external FAN Courier API services to provide shipping functionality. Data is transmitted to these third-party services as described below:

**FAN Courier eCommerce API** (`https://ecommerce.fancourier.ro/`)

Used for:
* Authentication and authorization token generation
* Real-time shipping rate calculation based on destination and package details
* Service availability checking for specific locations

Data sent:
* Authentication: `/authShop` - Client credentials (username, password, client ID), website domain
* Rate calculation: `/get-tariff` - Destination address, package weight, dimensions, declared value, website domain
* Service availability: `/check-service` - Destination locality, website domain

When data is sent:
* During plugin configuration (credential verification)
* When customers view cart/checkout pages (shipping rate calculation)
* When checking service availability for customer addresses

**FAN Courier REST API** (`https://api.fancourier.ro/`)

Used for:
* JWT authentication for API access
* AWB (shipping label) generation and management
* PDF label generation for printing
* Real-time package tracking and status updates
* AWB reports and history

Data sent:
* Authentication: `/login` - Client credentials (username, password)
* AWB generation: `/intern-awb` - Sender details (name, address, contact), recipient details (name, address, phone), package details (weight, dimensions, contents), payment information (COD amount, bank account), delivery instructions
* Label download: `/awb/label` - AWB number, client ID
* Tracking: `/reports/awb/tracking` - AWB number, client ID
* AWB reports: `/reports/awb` - Client ID, date range for reports

When data is sent:
* During plugin configuration (credential verification)
* When store admin generates AWB labels (manual or automatic)
* When downloading PDF labels for shipping
* During automated tracking synchronization (scheduled background task)
* When viewing AWB history and reports

**Legal Information**

By using this plugin, you acknowledge that customer and order data will be transmitted to FAN Courier's servers for shipping purposes. You are responsible for ensuring compliance with applicable data protection regulations (GDPR, etc.) and obtaining necessary customer consent.

* FAN Courier General Terms and Conditions: https://www.fancourier.ro/conditii-generale-privind-furnizarea-serviciilor-postale/
* FAN Courier Privacy Policy: https://www.fancourier.ro/politica-de-confidentialitate/
* FAN Courier Personal Data Processing Policy: https://www.fancourier.ro/politica-de-prelucrare-a-datelor-cu-caracter-personal/

**Data Security**

* All API communications use HTTPS encryption
* API credentials are stored securely in WordPress database
* No customer data is stored on third-party servers beyond what's necessary for shipping operations
* You can enable debug logging to monitor all API communications (disable in production for security)

= Roadmap =

Planned features for future releases:
* Multiple sender locations
* Return AWB generation
* Pickup scheduling
* Express delivery options
* Bulk tracking updates
* Custom email notifications with tracking links
* Integration with popular page builders

= Contributing =

This plugin is open source. Contributions are welcome via GitHub.

== License ==

This plugin is licensed under GPLv2 or later.

Copyright (C) 2024-2026 Hurubaru George Emanuel

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see https://www.gnu.org/licenses/gpl-2.0.html.
