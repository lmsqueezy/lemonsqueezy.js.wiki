# getVariant

Retrieves the variant with the given ID.

## Usage

```ts
import { type Variant, getVariant } from '@lemonsqueezy/lemonsqueezy.js';

const variantId = 234567;
const { statusCode, error, data } = await getVariant(variantId);
```

With related resources:

```ts
import { type GetVariantParams, type Variant, getVariant } from '@lemonsqueezy/lemonsqueezy.js';

const variantId = 234567;
const { statusCode, error, data } = await getVariant(variantId, { include: ['product'] });
```

## Type Declarations

```ts
/**
 * Retrieve a variant.
 *
 * @param variantId The given variant id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A variant object.
 */
declare function getVariant(variantId: number | string, params?: GetVariantParams): Promise<FetchResponse<Variant>>;
```

## Returns

Returns a variant object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Variant | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/variants/index.ts#L12-L17) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/variants/types.ts#L145) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/variants/index.test.ts#L124-L306)

# listVariants

Returns a paginated list of variants.

## Usage

```ts
import { type ListVariants, listVariants } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listVariants();
```

With filter:

```ts
import { type ListVariants, type ListVariantsParams, listVariants } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listVariants({ filter: { productId: 234567 } });
```

With pagination:

```ts
import { type ListVariants, type ListVariantsParams, listVariants } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listVariants({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListVariants, type ListVariantsParams, listVariants } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listVariants({ include: ['product'] });
```

## Type Declarations

```ts
/**
 * List all variants
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.productId] (Optional) Only return variants belonging to the product with this ID.
 * @param [params.filter.status] (Optional) Only return variants with this status.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of variant objects ordered by `sort`.
 */
declare function listVariants(params?: ListVariantsParams): Promise<FetchResponse<ListVariants>>;
```

## Returns

Returns a paginated list of variant objects ordered by sort.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListVariants | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/variants/index.ts#L32-L36) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/variants/types.ts#L146) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/variants/index.test.ts#L15-L122)
