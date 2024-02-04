# getProduct

Retrieves the product with the given ID.

## Usage

```ts
import { type Product, getProduct } from '@lemonsqueezy/lemonsqueezy.js';

const productId = 234567;
const { statusCode, error, data } = await getProduct(productId);
```

With related resources:

```ts
import { type GetProductParams, type Product, getProduct } from '@lemonsqueezy/lemonsqueezy.js';

const productId = 234567;
const { statusCode, error, data } = await getProduct(productId, { include: ['store'] });
```

## Type Declarations

```ts
/**
 * Retrieve a product.
 *
 * @param productId The given product id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A product object.
 */
declare function getProduct(productId: number | string, params?: GetProductParams): Promise<FetchResponse<Product>>;
```

## Returns

Returns a product object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Product | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/products/index.ts#L12-L17) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/products/types.ts#L77) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/products/index.test.ts#L113-L253)

# listProducts

Returns a paginated list of products.

## Usage

```ts
import { type ListProducts, listProducts } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listProducts();
```

With filter:

```ts
import { type ListProducts, type ListProductsParams, listProducts } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listProducts({ filter: { storeId: 123456 } });
```

With pagination:

```ts
import { type ListProducts, type ListProductsParams, listProducts } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listProducts({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListProducts, type ListProductsParams, listProducts } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listProducts({ include: ['store'] });
```

## Type Declarations

```ts
/**
 * List all products.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.storeId] (Optional) Only return products belonging to the store with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of product objects ordered by `name`.
 */
declare function listProducts(params?: ListProductsParams): Promise<FetchResponse<ListProducts>>;
```

## Returns

Returns a paginated list of product objects ordered by `name`.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListProducts | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/products/index.ts#L31-L35) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/products/types.ts#L78) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/products/index.test.ts#L13-L111)
