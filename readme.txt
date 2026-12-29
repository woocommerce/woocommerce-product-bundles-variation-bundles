=== Product Bundles - Variation Bundles ===

Contributors: automattic, woocommerce, SomewhereWarm
Tags: woocommerce, product, bundles, map, variation
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.1.0
WC requires at least: 8.2
WC tested up to: 11.4
License: GNU General Public License v3.0
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Now built into Product Bundles 8.10.0. This listing closes in February 2027.


== Description ==

**Variation bundles are now built into Product Bundles 8.10.0.** With that version or newer, you no longer need this plugin. Keep this plugin active until you run that version or newer and have checked that the feature works. Then deactivate and delete it. Your links between variations and bundles are kept. Check **Broken variation links** in the WooCommerce status report. While **Variation bundles** is on, shoppers cannot buy the variations that it counts. If **Variation bundles** is on and the number is above 0, open the products with linked variations. In the **Variations** tab, look for a **Variation Bundle** field that shows only an ID, such as #123, or shows a product that is not a bundle. Choose a bundle again, or clear the field and check the price, stock and shipping settings of the variation. Nothing is removed automatically.

If you already removed this plugin, update Product Bundles and turn on **Variation bundles** under WooCommerce > Settings > Products > Product Bundles. Your saved links are still there.

If this plugin works with your current version of Product Bundles, you can keep using both. The plugin gets no new features, and only fixes for serious security problems until this listing closes. Block-based add to cart and the Store API work with linked variations only in Product Bundles 8.10.0 or newer.

**This listing closes in February 2027.** After that, the plugin gets no updates and is no longer offered in the WordPress.org plugin directory. It keeps working on stores that have it, with their current version of Product Bundles.

Free mini-extension for [WooCommerce Product Bundles](https://woocommerce.com/products/product-bundles/) that allows you to map variations to static Product Bundles.

Useful if you, for example:

* Want to bundle together Hoodies and T-Shirts, and need a way to let customers choose their **Size** once, and then add the right Bundle to their cart.
* Are selling wine in bottles, boxes or pallets, and have created the box and pallet using Product Bundles. Now, you need a way to let customers choose a single bottle, a box, or a pallet.

**Important**: This plugin requires the official [WooCommerce Product Bundles](https://woocommerce.com/products/product-bundles/) extension. You need this plugin only with Product Bundles older than 8.10.0.

== Installation ==

This plugin requires the official [WooCommerce Product Bundles](https://woocommerce.com/products/product-bundles/) extension. You need this plugin only with Product Bundles older than 8.10.0.


== Screenshots ==

1. A Product Bundle mapped to a variation.


== Changelog ==

= 2.1.0 =
* Important - Last planned release. Variation bundles are now built into Product Bundles 8.10.0.
* Fix - Fixed a fatal error in the CSV export when a linked bundle was deleted.
* Fix - Fixed a fatal error when a variation was linked to a product that is not a bundle. Such a variation can no longer be purchased.
* Fix - Fixed a fatal error when Product Bundles is active, but does not support the installed version of WooCommerce.

= 2.0.2 =
* Fix - Fixed compatibility issue with Email Improvements.

= 2.0.1 =
* Tweak - Updated author links.

= 2.0.0 =
* Important - New: PHP 7.4+ is now required.
* Important - New: WooCommerce 8.2+ is now required.
* Important - New: WordPress 6.2+ is now required.
* Important - New: Product Bundles 8.0+ is now required.

= 1.1.4 =
* Feature - Declared compatibility with the new High-Performance order tables.

= 1.1.3 =
* Fix - Make sure Variation Bundle prices respect tax display settings.

= 1.1.2 =
* Fix - Fixed fatal error that showed up when bundling a Variable Product with Variation Bundles.

= 1.1.1 =
* Fix - Make sure variation fields are saved correctly when removing a saved Variation Bundle.

= 1.1.0 =
* Feature - Inherit variation props from the specified Variation Bundle.
* Feature - Add compatibility with the WooCommerce Importer/Exporter.
* Tweak - Hide core variation fields when specifying a Variation Bundle.
* Tweak - Declared compatibility with latest WordPress and WooCommerce versions.

= 1.0.3 =
* Tweak - Declared compatibility with latest WordPress and WooCommerce versions.

= 1.0.2 =
* Fix - Fixed an error when variation IDs are not posted correctly while adding Variable products to the cart.

= 1.0.1 =
* Tweak - Redirect users back to the Variable Product page when clicking cart item.

= 1.0.0 =
* Initial Release.


== Upgrade Notice ==

= 2.1.0 =
Last planned release. Variation bundles are now part of Product Bundles 8.10.0. Keep this plugin active until you run that version or newer and have checked that the feature works. Then deactivate and delete it. Your settings and data are kept.

= 1.1.2 =
Fixed fatal error affecting bundled Variable Products with Variation Bundles.
