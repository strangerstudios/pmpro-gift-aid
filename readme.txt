=== Paid Memberships Pro - Gift Aid Add On ===
Contributors: strangerstudios
Tags: paid memberships pro, pmpro, membership, uk, gift aid
Requires at least: 5.4
Tested up to: 7.2
Stable tag: 0.2.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Add a checkbox to Opt In to the UK Gift Aid Tax-Incentive on Membership Checkout.

== Description ==
Gift Aid allows individuals who are subject to UK income tax to complete a simple, short declaration that they are a UK taxpayer. If you don’t know what Gift Aid is – you probably don't need this.

This Add On allows you to add a checkbox to membership checkout so customers can opt in to Gift Aid.

This plugin requires Paid Memberships Pro. 

== Installation ==

1. Upload the `pmpro-gift-aid` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.
1. There are no settings. The Gift Aid checkbox shows at checkout for paid levels, and for levels with donations when the Donations Add On is active.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the issues section of GitHub and we'll fix it as soon as we can. Thanks for helping. https://github.com/strangerstudios/pmpro-gift-aid/issues

== Changelog ==

= 0.2.4 - 2026-12-09 =
* BUG FIX: Fixed an issue where the Gift Aid line was not included in the admin checkout email for Pay by Check orders. #28 (@dparker1005)
* BUG FIX: Fixed the readme installation steps, which referred to Donations settings that this Add On does not have. #29 (@dparker1005)

= 0.2.3 - 2026-12-07 =
* BUG FIX: Fixed the Gift Aid line in the admin checkout email always showing "No" on translated sites. Edited email templates that don't include the default order details paragraph now get the Gift Aid line too. #27 (@dparker1005)

= 0.2.2 - 2026-11-19 =
* ENHANCEMENT: Recurring orders now get the Gift Aid note from the subscription's original order, so renewals show the correct Gift Aid value on invoices and in the Orders CSV export. #25 (@dparker1005)
* ENHANCEMENT: Checkout orders now record "Gift Aid: No" when the Gift Aid box is left unchecked. #25 (@dparker1005)

= 0.2.1 - 2026-09-29 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #23 (@dparker1005)
* BUG FIX: Fixed an issue where a member's Gift Aid opt-in could be overwritten when an offsite gateway such as PayPal Standard completed the checkout. #24 (@dparker1005)

= 0.2 - 2024-10-19 =
* ENHANCEMENT: Updated the frontend UI for compatibility with PMPro v3.1. #18 (@MaximilianoRicoTabo, @kimcoleman)
* ENHANCEMENT: Added compatibility for the Donations Add On for Paid Memberships Pro. #18 (@kimcoleman)
* ENHANCEMENT: Added filter `pmproga_show_gift_aid_at_checkout` to show or hide the gift aid checkbox. #18 (@kimcoleman)
* BUG FIX: Fixed compatibility with admin checkout email templates updated in PMPro v3.0. #19 (@MaximilianoRicoTabo)
* BUG FIX: Fixed bug where Gift Aid user meta was not set if unchecked. #17 (@MaximilianoRicoTabo)

= .1.2 =
* BUG FIX: Fixed issue where gift aid data wasn't being saved into user meta after checkout with PayPal Standard.

= .1.1 =
* BUG FIX: Fixed issue where gift aid data wasn't being saved into user meta after checkout with some gateways.
* BUG FIX: Fixed a warning.

= .1 =
* This is the initial version of the plugin.