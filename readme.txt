=== HDWebmobile Bulk Pricing ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: bulk discount, quantity discount, tiered pricing, volume pricing, wholesale discount
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Give quantity-tiered discounts on any product: buy more, pay less per item, with the pricing table shown on the product page and checked in cart.

== Description ==

HDWebmobile Bulk Pricing gives every customer a percentage off when they buy enough of the same product -- "Buy 3 or more and save 10%", "Buy 10 or more and save 20%". Tiers apply store-wide; any individual product can opt out from its own Product data panel.

= Key Features =
* Any number of quantity tiers, each with its own threshold, percentage, and customer-facing label
* Applies automatically in the cart based on quantity -- no coupon code needed
* Per-product opt-out
* A tier summary shown automatically on the product page
* Works on classic and block-based Cart and Checkout (the discount is applied at the cart-calculation level, not a template hook)

= Technical & Security Highlights =
* **Discounts calculated on your server.** The discount is always the product's current price times the tier percentage you set. Nothing the shopper sends can change it.
* **Safe labels.** Tier labels are plain text, cleaned when saved and escaped when shown.
* **Only shop managers can edit tiers.**
* **Block and classic Checkout.** The discount is applied when cart totals are calculated, so it shows on the block-based and the classic Cart and Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Tiers are store-wide, not per-product or per-category (a product can only be included or fully excluded)
* The discount is a percentage off the product's current price (including any active sale or other price adjustment already applied) -- it is not stacked as a separate line-item coupon
* No "buy X of category Y" style tiers in this version -- quantity is counted per individual product

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-bulk-pricing/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-bulk-pricing/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-bulk-pricing` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Bulk Pricing** to add your first tier.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The discount is applied when cart totals are calculated, so it shows on the block-based and the classic Cart and Checkout.

= Will it work with my theme? =
The tier table is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add tiers =
On the Bulk Pricing tab, set a minimum quantity, a discount percentage, and a label for each tier.

= 2. Customers see it automatically =
The product page shows the available tiers, and the discount applies the moment enough units are in the cart.

= 3. Exclude a product =
On that product's Product data panel (General tab), tick "Exclude from bulk pricing".

== Screenshots ==

1. The Bulk Pricing settings tab.
2. The tier summary on a product page.
3. The discount applied in the cart.

== Changelog ==

= 1.0.0 =
* Initial release: store-wide quantity-tiered discounts with per-product opt-out, capability- and nonce-gated configuration, every label sanitised and escaped.
