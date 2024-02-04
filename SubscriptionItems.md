# updateSubscriptionItem

Update a subscription item.

## Usage

```ts
import { type SubscriptionItem, updateSubscriptionItem } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionItemId = 234567;
const quantity = 10;
const { statusCode, error, data } = await updateSubscriptionItem(subscriptionItemId, quantity);
```

## Type Declarations

```ts
/**
 * Update a subscription item.
 *
 * Note: this endpoint is only used with quantity-based billing. If the related subscription's product/variant has usage-based billing enabled, this endpoint will return a `422 Unprocessable Entity` response.
 *
 * @param subscriptionItemId The given subscription item id.
 * @param quantity The unit quantity of the subscription.
 * @returns A subscription item object.
 */
declare function updateSubscriptionItem(subscriptionItemId: string | number, quantity: number): Promise<FetchResponse<SubscriptionItem>>;
```

## Returns

Returns a subscription item object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: SubscriptionItem | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/index.ts#L66-L81) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/types.ts#L38) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptionItems/index.test.ts#L214-L250)

# getSubscriptionItem

Retrieves the subscription item with the given ID.

## Usage

```ts
import { type SubscriptionItem, getSubscriptionItem } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionItemId = 234567;
const { statusCode, error, data } = await getSubscriptionItem(subscriptionItemId);
```

With related resources:

```ts
import { type SubscriptionItem, type GetSubscriptionItemParams, getSubscriptionItem } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionItemId = 234567;
const { statusCode, error, data } = await getSubscriptionItem(subscriptionItemId, { include: ['subscription'] });
```

## Type Declarations

```ts
/**
 * Retrieve a subscription item.
 *
 * @param subscriptionItemId The given subscription item id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A subscription item object.
 */
declare function getSubscriptionItem(subscriptionItemId: number | string, params?: GetSubscriptionItemParams): Promise<FetchResponse<SubscriptionItem>>;
```

## Returns

Returns a subscription item object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: SubscriptionItem | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/index.ts#L18-L22) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/types.ts#L38) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptionItems/index.test.ts#L118-L180)

# getSubscriptionItemCurrentUsage

Retrieves the unit usage for a subscription item for the current billing period.

## Usage

```ts
import { type SubscriptionItemCurrentUsage, getSubscriptionItemCurrentUsage } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionItemId = 234567;
const { statusCode, error, data } = await getSubscriptionItemCurrentUsage(subscriptionItemId);
```

## Type Declarations

```ts
/**
 * Retrieve a subscription item's current usage.
 *
 * Note: this endpoint is only for subscriptions with usage-based billing enabled. It will return a `404 Not Found` response if the related subscription product/variant does not have usage-based billing enabled.
 *
 * @param subscriptionItemId The given subscription item id.
 * @returns A meta object containing usage information.
 */
declare function getSubscriptionItemCurrentUsage(subscriptionItemId: number | string): Promise<FetchResponse<SubscriptionItemCurrentUsage>>;
```

## Returns

Returns a meta object containing usage information.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: SubscriptionItemCurrentUsage | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/index.ts#L32-L37) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/types.ts#L39) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptionItems/index.test.ts#L182-L212)

# listSubscriptionItems

Returns a paginated list of subscription items.

## Usage

```ts
import { type ListSubscriptionItems, listSubscriptionItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptionItems();
```

With filter:

```ts
import { type ListSubscriptionItems, type ListSubscriptionItemsParams, listSubscriptionItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptionItems({ filter: { subscriptionId: 345678 } });
```

With pagination:

```ts
import { type ListSubscriptionItems, type ListSubscriptionItemsParams, listSubscriptionItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptionItems({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListSubscriptionItems, type ListSubscriptionItemsParams, listSubscriptionItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptionItems({ include: ['subscription'] });
```

## Type Declarations

```ts
/**
 * List all subscription items.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.subscriptionId] (Optional) Only return subscription items belonging to a subscription with this ID.
 * @param [params.filter.priceId] (Optional) Only return subscription items belonging to a price with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of subscription item objects ordered by `created_at` (descending).
 */
declare function listSubscriptionItems(params?: ListSubscriptionItemsParams): Promise<FetchResponse<ListSubscriptionItems>>;
```

## Returns

Returns a paginated list of subscription item objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListSubscriptionItems | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/index.ts#L51-L55) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptionItems/types.ts#L46) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptionItems/index.test.ts#L22-L116)
