👋 Hey there,

This wiki page provides detailed information on function usage, including parameters, return values, and examples.

For the complete Lemon Squeezy API docs, please read the [API introduction page](https://docs.lemonsqueezy.com/api) to understand how the API works.

---

- Only three functions (`activateLicense`,`validateLicense`, `deactivateLicense`) operate without requiring an API key. To use other functions, you must use `lemonSqueezySetup` to configure the `apiKey` before utilization.

- For functions starting with `get` (`getXXX` functions), the parameters include a required `id` parameter and an optional `params` object parameter. The `params` object parameter includes an optional `include` property (an array of strings) to specify the **related resources** to include in the response.

- For functions starting with `list` (listXXXs functions), the parameters include an optional `params` object parameter, which includes the optional `filter`, `include`, and `page` properties. For more information on how these three attributes are used, see the functions usage notes below.

- For functions starting with `create` and `update` (createXXX and updateXXX functions), the parameters include a required `id` parameter and an **information object** for creating or updating.

- For functions starting with `cancel` and `delete` (cancelXXX and deleteXXX methods), the parameter includes a required `id` parameter.

- The function return value is an object containing three attributes: `statusCode`, `error`, and `data`. `statusCode` is the status code of the request, `error` may be a request error, response error, or null, and `data` is the response data from the Lemon Squeezy API.

> [!CAUTION]
>
> Be sure to keep your API keys secure! Do not share your API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

---

# Functions Usage

## Setup

- [`lemonSqueezySetup`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/lemonSqueezySetup) - initialization configuration

## Users

- [`getAuthenticatedUser`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Users) - retrieve the authenticated user

## Stores

- [`getStore`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Stores#getstore) - retrieve a store
- [`listStores`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Stores#listStores) - list all stores

## Customers

- [`createCustomer`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Customers#createcustomer) - create a customer
- [`updateCustomer`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Customers#updateCustomer) - update a customer
- [`archiveCustomer`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Customers#archiveCustomer) - archive a customer
- [`getCustomer`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Customers#getCustomer) - retrieve a customer
- [`listCustomers`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Customers#listCustomers) - list all customers

## Products

- [`getProduct`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Products#getproduct) - retrieve a product
- [`listProducts`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Products#listProducts) - list all products

## Variants

- [`getVariant`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Variants#getVariant) - retrieve a variant
- [`listVariants`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Variants#listVariants) - list all variants

## Prices

- [`getPrice`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Prices#getPrice) - retrieve a price
- [`listPrices`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Prices#listPrices) - list all prices

## Files

- [`getFile`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Files#getFile) - retrieve a file
- [`listFiles`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Files#listFiles) - list all files

## Orders

- [`getOrder`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Orders#getOrder) - retrieve an order
- [`listOrders`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Orders#listOrders) - list all orders
- [`generateOrderInvoice`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Orders#generateOrderInvoice) - generate order invoice
- [`issueOrderRefund`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Orders#issueOrderRefund) - issue order refund

## Order Items

- [`getOrderItem`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/OrderItems#getOrderItem) - retrieve an order item
- [`listOrderItems`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/OrderItems#listOrderItems) - list all order items

## Subscriptions

- [`updateSubscription`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Subscriptions#updateSubscription) - update a subscription
- [`cancelSubscription`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Subscriptions#cancelSubscription) - cancel a Subscription
- [`getSubscription`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Subscriptions#getSubscription) - retrieve a subscription
- [`listSubscriptions`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Subscriptions#listSubscriptions) - list all subscriptions

## Subscription Invoices

- [`getSubscriptionInvoice`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionInvoices#getSubscriptionInvoice) - retrieve a subscription invoice
- [`listSubscriptionInvoices`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionInvoices#listSubscriptionInvoices) - list all subscription invoices

## Subscription Items

- [`updateSubscriptionItem`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionItems#updateSubscriptionItem) - update a subscription item
- [`getSubscriptionItem`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionItems#getSubscriptionItem) - retrieve a subscription item
- [`getSubscriptionItemCurrentUsage`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionItems#getSubscriptionItemCurrentUsage) - retrieve a subscription item's current usage
- [`listSubscriptionItems`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/SubscriptionItems#listSubscriptionItems) - list all subscription items

## Usage Records

- [`createUsageRecord`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/UsageRecords#createUsageRecord) - create a usage record
- [`getUsageRecord`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/UsageRecords#getUsageRecord) - retrieve a usage record
- [`listUsageRecords`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/UsageRecords#listUsageRecords) - list all usage records

## Discounts

- [`createDiscount`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Discounts#createDiscount) - create a discount
- [`deleteDiscount`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Discounts#deleteDiscount) - delete a discount
- [`getDiscount`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Discounts#getDiscount) - retrieve a discount
- [`listDiscounts`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Discounts#listDiscounts) - list all discounts

## Discount Redemptions

- [`getDiscountRedemption`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/DiscountRedemptions#getDiscountRedemption) - retrieve a discount redemption
- [`listDiscountRedemptions`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/DiscountRedemptions#listDiscountRedemptions) - list all discount redemptions

## License Keys

- [`updateLicenseKey`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/LicenseKeys#updateLicenseKey) - update a license key
- [`getLicenseKey`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/LicenseKeys#getLicenseKey) - retrieve a license key
- [`listLicenseKeys`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/LicenseKeys#listLicenseKeys) - list all license keys

## License Key Instances

- [`getLicenseKeyInstance`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/LicenseKeyInstances#getLicenseKeyInstance) - retrieve a license key instance
- [`listLicenseKeyInstances`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/LicenseKeyInstances#listLicenseKeyInstances) - list all license key instances

## Checkouts

- [`createCheckout`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Checkouts#createCheckout) - create a checkout
- [`getCheckout`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Checkouts#getCheckout) - retrieve a checkout
- [`listCheckouts`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Checkouts#listCheckouts) - list all checkouts

## Webhooks

- [`createWebhook`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Webhooks#createWebhook) - create a webhook
- [`updateWebhook`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Webhooks#updateWebhook) - update a webhook
- [`deleteWebhook`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Webhooks#deleteWebhook) - delete a webhook
- [`getWebhook`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Webhooks#getWebhook) - retrieve a webhook
- [`listWebhooks`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/Webhooks#listWebhooks) - list all webhooks

## License API

> The following three functions do not require the use of an api key.

- [`ActivateLicense`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/License#ActivateLicense) - activate a license key
- [`ValidateLicense`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/License#ValidateLicense) - validate a license key
- [`DeactivateLicense`](https://github.com/lmsqueezy/lemonsqueezy.js/wiki/License#DeactivateLicense) - deactivate a license key
