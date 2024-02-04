# getOrder

Retrieves the order with the given ID.

## Usage

```ts
import { type Order, getOrder } from '@lemonsqueezy/lemonsqueezy.js';

const orderId = 234567;
const { statusCode, error, data } = await getOrder(orderId);
```

With related resources:

```ts
import { type GetOrderParams, type Order, getOrder } from '@lemonsqueezy/lemonsqueezy.js';

const orderId = 234567;
const { statusCode, error, data } = await getOrder(orderId, { include: ['store'] });
```

## Type Declarations

```ts
/**
 * Retrieve an order.
 *
 * @param orderId The given order id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns An order object.
 */
declare function getOrder(orderId: number | string, params?: GetOrderParams): Promise<FetchResponse<Order>>;
```

## Returns

Returns an order object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Order | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orders/index.ts#L19-L24) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orders/types.ts#L211) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/orders/index.test.ts#L172-L434)

# listOrders

Returns a paginated list of orders.

## Usage

```ts
import { type ListOrders, listOrders } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrders();
```

With filter:

```ts
import { type ListOrders, type ListOrdersParams, listOrders } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrders({ filter: { storeId: 234567 } });
```

With pagination:

```ts
import { type ListOrders, type ListOrdersParams, listOrders } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrders({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListOrders, type ListOrdersParams, listOrders } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrders({ include: ['store'] });
```

## Type Declarations

```ts
/**
 * List all orders.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.storeId] (Optional) Only return orders belonging to the store with this ID.
 * @param [params.filter.userEmail] (Optional) Only return orders where the `user_email` field is equal to this email address.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of order objects ordered by `created_at` (descending).
 */
declare function listOrders(params?: ListOrdersParams): Promise<FetchResponse<ListOrders>>;
```

## Returns

Returns a paginated list of order objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListOrders | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orders/index.ts#L39-L43) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orders/types.ts#L212) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/orders/index.test.ts#L15-L170)
