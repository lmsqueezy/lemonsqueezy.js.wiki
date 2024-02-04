# getDiscountRedemption

Retrieves the discount redemption with the given ID.

## Usage

```ts
import { type DiscountRedemption, getDiscountRedemption } from '@lemonsqueezy/lemonsqueezy.js';

const discountRedemptionId = 456789;
const { statusCode, error, data } = await getDiscountRedemption(discountRedemptionId);
```

With related resources:

```ts
import { type DiscountRedemption, type GetDiscountRedemptionParams, getDiscountRedemption } from '@lemonsqueezy/lemonsqueezy.js';

const discountRedemptionId = 456789;
const { statusCode, error, data } = await getDiscountRedemption(discountRedemptionId, { include: ['discount'] });
```

## Type Declarations

```ts
/**
 * Retrieve a discount redemption.
 *
 * @param discountRedemptionId The given discount redemption id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A discount redemption object.
 */
declare function getDiscountRedemption(discountRedemptionId: number | string, params?: GetDiscountRedemptionParams): Promise<FetchResponse<DiscountRedemption>>;
```

## Returns

Returns a discount redemption object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: DiscountRedemption | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/discountRedemptions/index.ts#L17-L22) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/discountRedemptions/types.ts#L48-L51) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/discountRedemptions/index.test.ts#L136-L246)

# listDiscountRedemptions

Returns a paginated list of discount redemptions.

## Usage

```ts
import { type ListDiscountRedemptions, listDiscountRedemptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listDiscountRedemptions();
```

With filter:

```ts
import { type ListDiscountRedemptions, type ListDiscountRedemptionsParams, listDiscountRedemptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listDiscountRedemptions({ filter: { discountId: 234567 } });
```

With pagination:

```ts
import { type ListDiscountRedemptions, type ListDiscountRedemptionsParams, listDiscountRedemptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listDiscountRedemptions({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListDiscountRedemptions, type ListDiscountRedemptionsParams, listDiscountRedemptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listDiscountRedemptions({ include: ['discount'] });
```

## Type Declarations

```ts
/**
 * List all discount redemptions.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.discountId] (Optional) Only return discount redemptions belonging to the discount with this ID.
 * @param [params.filter.orderId] (Optional) Only return discount redemptions belonging to the order with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of discount redemption objects ordered by `created_at` (descending).
 */
declare function listDiscountRedemptions(params?: ListDiscountRedemptionsParams): Promise<FetchResponse<ListDiscountRedemptions>>;
```

## Returns

Returns a paginated list of discount redemption objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListDiscountRedemptions | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/discountRedemptions/index.ts#L37-L41) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/discountRedemptions/types.ts#L52-L56) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/discountRedemptions/index.test.ts#L15-L134)
