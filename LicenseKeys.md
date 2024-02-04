# updateLicenseKey

Update a license key with the given ID.

## Usage

```ts
import { type UpdateLicenseKey, type LicenseKey, updateLicenseKey } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKeyId = 234567;
const { statusCode, error, data } = await updateLicenseKey(licenseKeyId, { activationLimit: 5, disabled: false });
```

## Type Declarations

```ts
/**
 * Update a license key.
 *
 * @param licenseKeyId The license key id.
 * @param licenseKey (Optional) Values to be updated.
 * @param [licenseKey.activationLimit] (Optional) The activation limit of this license key. Assign `null` to set the activation limit to "unlimited".
 * @param [licenseKey.disabled] (Optional) If `true`, the license key will have "disabled" status.
 * @returns A license key object.
 */
declare function updateLicenseKey(licenseKeyId: string | number, licenseKey: UpdateLicenseKey): Promise<FetchResponse<LicenseKey>>;
```

## Returns

Returns a license key object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: LicenseKey | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/index.ts#L55-L72) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/types.ts#L125) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/licenseKeys/index.test.ts#L386-L559)

# getLicenseKey

Retrieves the license key with the given ID.

## Usage

```ts
import { type LicenseKey, getLicenseKey } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKeyId = 234567;
const { statusCode, error, data } = await getLicenseKey(licenseKeyId);
```

With related resources:

```ts
import { type LicenseKey, type GetLicenseKeyParams, getLicenseKey } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKeyId = 234567;
const { statusCode, error, data } = await getLicenseKey(licenseKeyId, { include: ['order'] });
```

## Type Declarations

```ts
/**
 * Retrieve a license key.
 *
 * @param licenseKeyId The license key id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A license key object.
 */
declare function getLicenseKey(licenseKeyId: number | string, params?: GetLicenseKeyParams): Promise<FetchResponse<LicenseKey>>;
```

## Returns

Returns a license key object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: LicenseKey | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/index.ts#L18-L23) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/types.ts#L125) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/licenseKeys/index.test.ts#L222-L384)

# listLicenseKeys

Returns a paginated list of license keys.

## Usage

```ts
import { type ListLicenseKeys, listLicenseKeys } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeys();
```

With filter:

```ts
import { type ListLicenseKeys, type ListLicenseKeysParams, listLicenseKeys } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeys({ filter: { storeId: 123456 } });
```

With pagination:

```ts
import { type ListLicenseKeys, type ListLicenseKeysParams, listLicenseKeys } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeys({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListLicenseKeys, type ListLicenseKeysParams, listLicenseKeys } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeys({ include: ['order'] });
```

## Type Declarations

```ts
/**
 * List all license keys.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.storeId] (Optional) Only return license keys belonging to the store with this ID.
 * @param [params.filter.orderId] (Optional) (Optional) Only return license keys belonging to the order with this ID.
 * @param [params.filter.orderItemId] (Optional) Only return license keys belonging to the order item with this ID.
 * @param [params.filter.productId] (Optional) Only return license keys belonging to the product with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of license key objects ordered by `id`.
 */
declare function listLicenseKeys(params?: ListLicenseKeysParams): Promise<FetchResponse<ListLicenseKeys>>;
```

## Returns

Returns a paginated list of license key objects ordered by `id`.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListLicenseKeys | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/index.ts#L40-L44) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeys/types.ts#L126) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/licenseKeys/index.test.ts#L19-L220)
