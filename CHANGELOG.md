# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to SFCC versioning practice where the Year is the
first number and the Month is the second number. The third number will be
bumped for multiple releases during one month.

<!-- BEGIN RELEASE NOTES -->
### [Unreleased]

### [26.12.0] - 2026-12-14

#### Changed
- Updated Klaviyo V3 API revision to 2026-10-15.

### [26.7.0] - 2026-07-17

#### Added
- Adds `klaviyoSFCCSiteID` window variable to enable Klaviyo Customer Hub
- Adds `int_klaviyo_customer_hub_sfra` cartridge for Customer Hub session auth and storefront routes (only needed for Customer Hub product)
- Adds `klaviyo_customer_hub_storefront_context` site preference and `KlaviyoCustomerHubOnsiteService`
- Recently-viewed product tracking on PDPs via `klaviyo.trackViewedItem`, piggybacking on the existing `Klaviyo-Event` remote include. Honors the `klaviyo_use_variation_group_id` site preference. Only fires for identified visitors.

#### Changed
- Wire existing mocha unit suite into the CI workflow so it runs on every pull request. Pins Node 20 via `.nvmrc`, commits `test/package-lock.json` for reproducible `npm ci`, and switches the `dw-api-mock` dependency to an HTTPS tarball so Actions runners can install without an SSH key.

#### Fixed
- Order Confirmation events now use `order.currencyCode` instead of session currency (including line-item price formatting via `priceCheck` / `captureBonusProduct` / `captureProductOptions`), so `value_currency` and formatted money fields stay correct when the event is sent from a Job outside the shopper session.
- Wraps Klaviyo service calls in `try/catch` so a Klaviyo API outage cannot break checkout. `trackEvent` returns `{ success: false }` on connection errors, timeouts, 5xx responses, or any thrown exception; `subscribeUser` no longer throws on null service responses.
- `subscribeUser` skips the SMS subscribe when the email call indicates Klaviyo is unresponsive (null, 5xx, or thrown exception), to avoid burning a second timeout window on a known-down service. 4xx responses still allow the SMS attempt.
- Klaviyo service-call error logs now include the HTTP status code, exception name, and stack, and classify failures as `4xx rejected` vs `unavailable (5xx)` so support can tell "Klaviyo is down" from "we sent a bad payload" at a glance.
- Restructures `Logger.getLogger` categories across the Klaviyo cartridges to a proper Log4j dot hierarchy (`Klaviyo.<core|sfra|siteGen>.<file>.<function>`), so BM Custom Log Settings admins can filter at any granularity (`custom.Klaviyo`, `custom.Klaviyo.core`, `custom.Klaviyo.core.utils`, or `custom.Klaviyo.core.utils.trackEvent`) instead of only "all Klaviyo or nothing". The `Klaviyo` prefix and `custom-Klaviyo-*.log` file name are preserved for backwards compatibility with existing Custom Log Settings.

### [26.5.0] - 2026-05-01

#### Changed
- Updates to Klaviyo API revision 2026-04-15. See https://developers.klaviyo.com/en/docs/changelog_

### [25.11.0] - 2025-11-04

#### Changed
- Updates to Klaviyo API revision 2025-10-15. See https://developers.klaviyo.com/en/docs/changelog_

### [25.8.0] - 25-08-18

#### Fixed
- Copies the $event_id field up to the top-level `unique_id` field on Order Confirmation events to prevent duplicate events being created on page reload.
- Updates event data extraction logic to use the parent product returned from `getParentProduct` to hydrate categories on events.
- Wraps clearCart in a Transaction to contain the business object update.

### [25.7.0] - 25-07-29

#### Added
- Site preference to optionally sync variation group identifiers instead of variation base product ids on events. This feature requires collaboration with the Klaviyo support team, as there are Klaviyo integration configurations that also must be set internally.
- Updates to Klaviyo API revision 2025-07-15. See https://developers.klaviyo.com/en/docs/changelog_

### [25.4.0] - 25-04-17

#### Added
- Updates to Klaviyo API 2025-04-15. See https://developers.klaviyo.com/en/v2025-04-15/reference/api_overview.

#### Changed
- Added `external_catalog_id` and `integration_key` key/value to the following client-side events
  * Searched Site
  * Viewed Category
  * Viewed Product
  * Started Checkout
  * Added to Cart
  * Order Confirmation

### [24.9.0] - 24-09-17

#### Added
- Added `SiteID` key/value to client-side events
- Added the following fields to the top level of Added to Cart events: `masterProductID`, `productID`, `price`, `productName` for use during segmentation.
- Added `value` and `value_currency` to the following events to unblock attribution value tracking in Klaviyo: Started Checkout, Order Confirmation, Viewed Product, Added to Cart

#### Changed
- Updates API revision to latest (2024-07-15)
- Updates klaviyo.js onsite javascript url to new format

#### Fixed
- Updated error handling for consent at checkout when a phone number is invalid

### [24.1.0] - 2024-01-18

#### Added
- Added X-Klaviyo-User-Agent header to Klaviyo API requests

### [23.7.0] - 2023-07-13

#### Added
- Added pre-commit to the repository and ran across all files
- Code-less, configurable onsite identification: Merchants can add a setting to have Klaviyo listen for email submission on any field on their site simply by providing a CSS selector. This allows Klaviyo to identify visitors without requiring the merchant to insert JS throughout the site.
- Branded events: Events from the cartridge can all be branded (since they are all normalized and sent server-side). This is a big unlock for prebuilt flows. This is default-enabled but configurable because merchants that migrate to this version may want to disable to avoid ‘breaking changes’ in preexisting flows.
- Checkout rebuild link: Started Checkout includes a link to rebuild the checkout.
- Consent at checkout site preference: Sync subscribers to a specified Klaviyo list ID

#### Changed
- Updated the legacy `_learnq` js object to the new `klaviyo` js object.
- Uses V3 APIs
- Better cross-architecture support and improved developer experience: Event triggering logic is standardized across SFRA and Site Genesis, improved code readability & maintainability by eliminating complex and unused code.

#### Fixed
- Event tracking reliability & setup time: Added OOTB tracking for “Added to Cart” (never fired unless a user was logged in on SFRA), increased event reliability by standardizing on backend trigger logic (and server-side events). This logic is not susceptible to front-end customizations, which were one of the most common reasons for events not triggering.

### [21.10.0] - 2021-10-14

#### Fixed

- Order Confirmation event will now correctly fire for orders with coupons.
- Order Confirmation will now correctly fire if product has no primary category.

#### Changed

- Rename sendEmail function to trackEvent
- Fix grammar/typos in comments and docstrings
- Remove unused functions from Core and SG cartridges
  - sendOrderEmail from Core emailUtils
  - sendKlaviyoShipmentEmail from SG Klaviyo.js controller
- Increased logging coverage for easier debugging
- Updated documentation included with cartridge

### [21.7.0] - 2021-7-27

#### Changed

- Remove unused functions from SFRA and Core cartridges
  - SFRA controller functions
    - FooterSubscribe
    - Subscribe
    - ShipmentConfirmation
  - buildCartDataLayer from SFRA klaviyoUtils
  - sendShipmentConfirmation from Core klaviyoUtils
- Removed unused pageFooter.isml file from SFRA cartridge

### [20.11.0] - 2020-11-25

#### Added

- Enable Prophet debugger to detect cartridge.
- Enable watch and upload cartridge with sgmf cli tool.
- Fix image size and email that can crash if empty.
- Add trackViewedItem for profile tracking.
<!-- END RELEASE NOTES -->

<!-- BEGIN LINKS -->
[Unreleased]: https://github.com/klaviyo/SFCC_Klaviyo/compare/26.12.0...HEAD
[26.12.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/26.7.0...26.12.0
[26.7.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/26.5.0...26.7.0
[26.5.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/25.11.0...26.5.0
[25.11.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/25.8.0...25.11.0
[25.8.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/25.7.0...25.8.0
[25.7.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/25.4.0...25.7.0
[25.4.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/24.9.0...25.4.0
[24.9.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/24.1.0...24.9.0
[24.1.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/23.7.0...24.1.0
[23.7.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/21.10.0...23.7.0
[21.10.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/21.7.0...21.10.0
[21.7.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/20.11.0...21.7.0
[20.11.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/20.1.0...20.11.0
[20.1.0]: https://github.com/klaviyo/SFCC_Klaviyo/compare/da798cc8d3aeda9465bc9c4bb65d5184e4116e4f...20.1.0
<!-- END LINKS -->

#### NOTE

- The CHANGELOG was created on 2020-11-25 and does not contain information about earlier releases
