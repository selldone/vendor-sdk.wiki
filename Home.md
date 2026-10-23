# Selldone Vendor SDK

![Selldone Vendor SDK](https://raw.githubusercontent.com/selldone/vendor-sdk/main/_docs/images/banner-vendor-sdk.jpg)

The **Vendor SDK** ([`@selldone/sdk-vendor`](https://www.npmjs.com/package/@selldone/sdk-vendor)) is the JavaScript
client for **vendor panels** in [Selldone®](https://selldone.com) multi-vendor marketplaces. A marketplace owner runs
the shop; each vendor that sells through it gets its own panel to oversee its products, manage inventory, receive
orders and handle fulfillment. This wiki shows how to build that panel.

## Start here

1. [Getting Started](Getting-Started): install the package, configure it, authenticate the vendor and make the
   first call.
2. [Vendor Panels and Marketplaces](Vendor-Panels-and-Marketplaces): understand vendors, vendor offers and what the
   owner manages versus what the vendor manages.
3. [JavaScript SDK](JavaScript-SDK): the full `window.$vendor` reference.

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, meta tags, authentication and a first working example |
| [Vendor Panels and Marketplaces](Vendor-Panels-and-Marketplaces) | Concepts, responsibilities and the owner-side API |
| [JavaScript SDK](JavaScript-SDK) | Every `window.$vendor` namespace and method |
| [Products and Inventory](Products-and-Inventory) | Recipes for listing products, stock, categories, tags, variants and bulk import |
| [Vendor API URL Builders](Vendor-API-URL-Builders) | The `window.VAPI` catalog: orders, payments, inventory, shipping, members and more |
| [FAQ](FAQ) | Common questions and troubleshooting |

## At a glance

```js
import { SelldoneCore } from "@selldone/core-js";
import { VendorSDK } from "@selldone/sdk-vendor";

SelldoneCore.Setup();
VendorSDK.Setup(); // window.VAPI + window.$vendor

const { products } = await window.$vendor.product.list(VENDOR_ID, 0, 25);
await window.$vendor.product.setQuantity(VENDOR_ID, products[0].id, 40);
```

## Where it fits

The marketplace owner uses the Selldone dashboard or the
[Backoffice SDK](https://github.com/selldone/backoffice-sdk/wiki) to manage vendors and their offers. Vendors use a
panel built with this SDK. Both build on [Selldone Core](https://github.com/selldone/core), and the Vue 3 backoffice
widgets in [Components](https://github.com/selldone/components/wiki) work in both modes.

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

- [Backoffice SDK](https://github.com/selldone/backoffice-sdk/wiki): owner-side API, including
  [Get Vendors List](https://github.com/selldone/backoffice-sdk/wiki/Get-Vendors-List) and
  [Vendor Products List](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Products-List)
- [Core](https://github.com/selldone/core): shared models, enums and helpers
- [Components](https://github.com/selldone/components/wiki): Vue 3 storefront and backoffice components
- [Storefront](https://github.com/selldone/storefront/wiki): the customer-facing marketplace storefront
- [All Selldone repositories](https://github.com/selldone)
