# updateSubscription

Update an existing subscription to specific parameters.

## Usage

```ts
import { type UpdateSubscription, updateSubscription } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionId = 234567;
const { statusCode, error, data } = await updateSubscription(subscriptionId, { cancelled: true });
```

## Type Declarations

```ts
/**
 * Update a subscription.
 *
 * @param subscriptionId The given subscription id.
 * @param subscription Subscription information that needs to be updated.
 * @returns A subscription object.
 */
declare function updateSubscription(subscriptionId: string | number, updateSubscription: UpdateSubscription): Promise<FetchResponse<Subscription>>;
```

## Returns

Returns a subscription object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Subscription | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/index.ts#L38-L61) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/types.ts#L255-L297) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptions/index.test.ts#L428-L561)

# cancelSubscription

Cancel an active subscription

## Usage

```ts
import { type Subscription, cancelSubscription } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionId = 234567;
const { statusCode, error, data } = await cancelSubscription(subscriptionId);
```

## Type Declarations

```ts
/**
 * Cancel a subscription.
 *
 * @param subscriptionId The given subscription id
 * @returns The Subscription object in a cancelled state.
 */
declare function cancelSubscription(subscriptionId: string | number): Promise<FetchResponse<Subscription>>;
```

## Returns

Returns the Subscription object in a cancelled state.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Subscription | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/index.ts#L69-L75) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/types.ts#L298) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptions/index.test.ts#L402-L426)

# getSubscription

Retrieves the subscription with the given ID.

## Usage

```ts
import { type Subscription, getSubscription } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionId = 234567;
const { statusCode, error, data } = await getSubscription(subscriptionId);
```

With related resources:

```ts
import { type Subscription, type GetSubscriptionParams, getSubscription } from '@lemonsqueezy/lemonsqueezy.js';

const subscriptionId = 234567;
const { statusCode, error, data } = await getSubscription(subscriptionId, { include: ['order'] });
```

## Type Declarations

```ts
/**
 * Retrieve a subscription.
 *
 * @param subscriptionId The given subscription id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A subscription object.
 */
declare function getSubscription(subscriptionId: number | string, params?: GetSubscriptionParams): Promise<FetchResponse<Subscription>>;
```

## Returns

Returns a subscription object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Subscription | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/index.ts#L24-L29) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/types.ts#L298) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptions/index.test.ts#L174-L400)

# listSubscriptions

Returns a paginated list of subscriptions.

## Usage

```ts
import { type ListSubscriptions, listSubscriptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptions();
```

With filter:

```ts
import { type ListSubscriptions, type ListSubscriptionsParams, listSubscriptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptions({ filter: { storeId: 123456 } });
```

With pagination:

```ts
import { type ListSubscriptions, type ListSubscriptionsParams, listSubscriptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptions({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListSubscriptions, type ListSubscriptionsParams, listSubscriptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listSubscriptions({ include: ['order'] });
```

## Type Declarations

```ts
/**
 * List all subscriptions.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter.storeId] (Optional) Only return subscriptions belonging to the store with this ID.
 * @param [params.filter.orderId] (Optional) Only return subscriptions belonging to the order with this ID.
 * @param [params.filter.orderItemId] (Optional) Only return subscriptions belonging to the order item with this ID.
 * @param [params.filter.productId] (Optional) Only return subscriptions belonging to the product with this ID.
 * @param [params.filter.variantId] (Optional) Only return subscriptions belonging to the variant with this ID.
 * @param [params.filter.userEmail] (Optional) Only return subscriptions where the `user_email` field is equal to this email address.
 * @param [params.filter.status] (Optional) Only return subscriptions with this status.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of subscription objects ordered by `created_at` (descending).
 */
declare function listSubscriptions(params?: ListSubscriptionsParams): Promise<FetchResponse<ListSubscriptions>>;
```

## Returns

Returns a paginated list of subscription objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListSubscriptions | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/index.ts#L94-L98) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/subscriptions/types.ts#L299-L303) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/subscriptions/index.test.ts#L25-L172)
