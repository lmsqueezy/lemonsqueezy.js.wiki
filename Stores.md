# getStore

Retrieves the store with the given ID.

## Usage

```ts
import { type Store, getStore } from '@lemonsqueezy/lemonsqueezy.js';

const storeId = 123456;
const { error, data, statusCode } = await getStore(123456);
```

With related resources:

```ts
import { type Store, type GetStoreParams, getStore } from '@lemonsqueezy/lemonsqueezy.js';

const storeId = 123456;
const { error, data, statusCode } = await getStore(123456, { include: ['store'] });
```

## Type Declarations

```ts
/**
 * Retrieve a store.
 *
 * @param storeId (Required) The given store id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A store object.
 */
declare function getStore(storeId: number | string, params?: GetStoreParams): Promise<FetchResponse<Store>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Store | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/stores/index.ts#L12-L15) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/stores/types.ts#L79) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/stores/index.test.ts#L87-L219)

# listStores

Returns a paginated list of stores.

## Usage

```ts
import { type ListStores, listStores } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listStores();
```

With pagination:

```ts
import { type ListStores, type ListStoresParams, listStores } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listStores({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListStores, listStores } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listStores({ include: ['products'] });
```

## Type Declarations

```ts
/**
 * List all stores.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of `store` objects ordered by name.
 */
declare function listStores(params?: ListStoresParams): Promise<FetchResponse<ListStores>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListStores | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/stores/index.ts#L27-L29) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/08f0717cd4d37ff6fc543740dceea1a0c4cb25f9/src/stores/types.ts#L80) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/stores/index.test.ts#L12-L85)
