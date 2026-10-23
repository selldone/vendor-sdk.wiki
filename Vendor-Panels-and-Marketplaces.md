# Vendor Panels and Marketplaces

A Selldone **marketplace** is a shop whose business model lets many independent vendors sell through one storefront.
This page explains the roles involved, how a vendor panel relates to the marketplace owner's dashboard, and which API
each side uses, so you know what to build with the Vendor SDK and what stays with the owner.

## Roles

| Role | Works in | API |
|---|---|---|
| **Marketplace owner** (and staff) | Selldone dashboard, or a custom dashboard | Backoffice API: `/shops/{shop_id}/...` ([Backoffice SDK](https://github.com/selldone/backoffice-sdk/wiki)) |
| **Vendor** (and its members) | Vendor panel | Vendor API: `/vendors/{vendor_id}/...` (this SDK) |
| **Customer** | Storefront | Storefront API ([Storefront SDK](https://github.com/selldone/storefront-sdk/wiki)) |

The marketplace features (vendors, vendor requests, marketplace products and orders, payouts, pricing and commission
models) are available only when the shop's business model is **marketplace**.

## Key concepts

- **Vendor**: a seller inside the marketplace, with its own profile, members, products, orders and payments. Every
  vendor API path starts with `/vendors/{vendor_id}`.
- **Vendor members**: users who can work in a vendor's panel. The vendor API has builders to list, add, edit and
  remove members and to accept or reject invitations (see [Vendor API URL Builders](Vendor-API-URL-Builders#members-and-access)).
- **Vendor request**: a user can apply to become a vendor of a shop (`POST /vendor-request`, with attachments). The
  owner approves or rejects requests in the marketplace dashboard.
- **Vendor product (offer)**: in a marketplace, one product can be sold by several vendors. Each vendor's offer has
  its own **price, quantity, variant and lead time**. Changing the global product does not change vendor offers.
- **Pricing plans**: when an offer uses a pricing plan, its final price is calculated from the vendor's raw price
  plus commission (see [Vendor Product Update](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Product-Update)).

## Who manages what

| Task | Marketplace owner (Backoffice API) | Vendor (Vendor API) |
|---|---|---|
| List vendors | `GET /shops/{shop_id}/vendors` ([docs](https://github.com/selldone/backoffice-sdk/wiki/Get-Vendors-List)) | `GET /vendors`: the vendors the user belongs to |
| Read a vendor | Vendor list and vendor profile in the dashboard | `GET /vendors/{vendor_id}` |
| Edit the vendor profile | Marketplace dashboard | `PUT /vendors/{vendor_id}` |
| List offers for a product | `GET /shops/{shop_id}/products/{product_id}/vendors` ([docs](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Products-List)) | `GET /vendors/{vendor_id}/products/{product_id}/vendors` |
| Assign a vendor to a product | `POST /shops/{shop_id}/products/{product_id}/vendors` ([docs](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Product-Add)) | Not available |
| Update an offer's price or stock | `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}` ([docs](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Product-Update)) | `PUT /vendors/{vendor_id}/inventory/{vendor_product_id}` |
| Remove an offer | `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}` ([docs](https://github.com/selldone/backoffice-sdk/wiki/Vendor-Product-Delete)) | `DELETE /vendors/{vendor_id}/inventory/{vendor_product_id}` |
| Manage own products | `/shops/{shop_id}/products/...` | `/vendors/{vendor_id}/products/...` |
| Process orders | Process center in the dashboard | `/vendors/{vendor_id}/orders...` |
| Payouts and payments | Marketplace payouts in the dashboard | `GET /vendors/{vendor_id}/payments` |

The owner-side vendor endpoints (`/shops/{shop_id}/products/{product_id}/vendors...`) are restricted to the
marketplace owner. A vendor cannot call them to change its own offers; it uses its vendor panel instead.

## One UI for both sides

The vendor wrappers mirror the backoffice wrappers. The same method names take `vendor_id` where the backoffice takes
`shop_id`:

| Backoffice SDK | Vendor SDK |
|---|---|
| `window.$backoffice.product.list(shop_id, offset, limit, options)` | `window.$vendor.product.list(vendor_id, offset, limit, options)` |
| `window.$backoffice.product.setQuantity(shop_id, product_id, quantity)` | `window.$vendor.product.setQuantity(vendor_id, product_id, quantity)` |
| `window.$backoffice.product.tags.set(shop_id, product_id, tags)` | `window.$vendor.product.tags.set(vendor_id, product_id, tags)` |
| `window.$backoffice.category.list(shop_id, offset, limit, options)` | `window.$vendor.category.list(vendor_id, offset, limit, options)` |

The backoffice widgets in [Components](https://github.com/selldone/components) use this to serve both panels with one
code base. In vendor-panel mode they call `window.$vendor`, otherwise `window.$backoffice`:

```js
(IS_VENDOR_PANEL
  ? window.$vendor.product.setQuantity(product.vendor_id, product.id, quantity)
  : window.$backoffice.product.setQuantity(product.shop_id, product.id, quantity)
).then(({ quantity }) => { /* … */ });
```

## Building a vendor panel: suggested scope

A typical vendor panel includes:

1. **Vendor switcher**: `GET /vendors` and `GET /vendors/{vendor_id}`.
2. **Products**: list, detail, stock, categories, tags and variants with `window.$vendor.product` (see
   [Products and Inventory](Products-and-Inventory)).
3. **Inventory offers**: `GET /vendors/{vendor_id}/inventory` and `PUT /vendors/{vendor_id}/inventory/{vendor_product_id}`.
4. **Orders and fulfillment**: order lists by type, order detail, state changes, tracking and rejections.
5. **Payments**: payments list and account transactions.
6. **Team**: members and invitations.

Items 3 to 6 use `window.VAPI` builders with `window.axios`; see [Vendor API URL Builders](Vendor-API-URL-Builders).

## Related

- [Getting Started](Getting-Started)
- [JavaScript SDK](JavaScript-SDK)
- [Backoffice SDK: vendor product management](https://github.com/selldone/backoffice-sdk/wiki#vendor-product-management-multi-vendor-marketplaces)
- [FAQ](FAQ)
