# getOrderItem

Retrieves the order item with the given ID.

## Usage

```ts
import { type OrderItem, getOrderItem } from '@lemonsqueezy/lemonsqueezy.js';

const orderItemId = 234567;
const { statusCode, error, data } = await getOrderItem(orderItemId);
```

With related resources:

```ts
import { type GetOrderItemParams, type OrderItem, getOrderItem } from '@lemonsqueezy/lemonsqueezy.js';

const orderItemId = 234567;
const { statusCode, error, data } = await getOrderItem(orderItemId, { include: ['order'] });
```

## Type Declarations

```ts
/**
 * Retrieve an order item.
 *
 * @param orderItemId The given order item id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns An order item object.
 */
declare function getOrderItem(orderItemId: number | string, params?: GetOrderItemParams): Promise<FetchResponse<OrderItem>>;
```

## Returns

Returns an order item object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: OrderItem | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orderItems/index.ts#L12-L17) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orderItems/types.ts#L62) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/orderItems/index.test.ts#L144-L260)

# listOrderItems

Returns a paginated list of order items.

## Usage

```ts
import { type ListOrderItems, listOrderItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrderItems();
```

With filter:

```ts
import { type ListOrderItems, type ListOrderItemsParams, listOrderItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrderItems({ filter: { orderId: 234567 } });
```

With pagination:

```ts
import { type ListOrderItems, type ListOrderItemsParams, listOrderItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrderItems({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListOrderItems, type ListOrderItemsParams, listOrderItems } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listOrderItems({ include: ['order'] });
```

## Type Declarations

```ts
/**
 * List all order items.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.orderId] (Optional) Only return order items belonging to the order with this ID.
 * @param [params.filter.productId] (Optional) Only return order items belonging to the product with this ID.
 * @param [params.filter.variantId] (Optional) Only return order items belonging to the variant with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of order item objects ordered by `id`.
 */
declare function listOrderItems(params?: ListOrderItemsParams): Promise<FetchResponse<ListOrderItems>>;
```

## Returns

Returns a paginated list of order item objects ordered by `id`.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListOrderItems | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orderItems/index.ts#L33-L37) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/orderItems/types.ts#L63) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/orderItems/index.test.ts#L16-L142)
