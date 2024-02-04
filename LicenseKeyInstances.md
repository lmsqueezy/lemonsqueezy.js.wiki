# getLicenseKeyInstance

Retrieves the license key instance with the given ID.

## Usage

```ts
import { type LicenseKeyInstance, getLicenseKeyInstance } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKeyInstanceId = 234567;
const { statusCode, error, data } = await getLicenseKeyInstance(licenseKeyInstanceId);
```

With related resources:

```ts
import { type LicenseKeyInstance, type GetLicenseKeyInstanceParams, getLicenseKeyInstance } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKeyInstanceId = 234567;
const { statusCode, error, data } = await getLicenseKeyInstance(licenseKeyInstanceId, { include: ['license-key'] });
```

## Type Declarations

```ts
/**
 * Retrieve a license key instance.
 *
 * @param licenseKeyInstanceId The given license key instance id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A license key instance object.
 */
declare function getLicenseKeyInstance(licenseKeyInstanceId: number | string, params?: GetLicenseKeyInstanceParams): Promise<FetchResponse<LicenseKeyInstance>>;
```

## Returns

Returns a license key instance object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: LicenseKeyInstance | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeyInstances/index.ts#L17-L22) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeyInstances/types.ts#L32-L35) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/licenseKeyInstances/index.test.ts#L119-L193)

# listLicenseKeyInstances

Returns a paginated list of license key instances.

## Usage

```ts
import { type ListLicenseKeyInstances, listLicenseKeyInstances } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeyInstances();
```

With filter:

```ts
import { type ListLicenseKeyInstances, type ListLicenseKeyInstancesParams, listLicenseKeyInstances } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeyInstances({ filter: { licenseKeyId: 234567 } });
```

With pagination:

```ts
import { type ListLicenseKeyInstances, type ListLicenseKeyInstancesParams, listLicenseKeyInstances } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeyInstances({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListLicenseKeyInstances, type ListLicenseKeyInstancesParams, listLicenseKeyInstances } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listLicenseKeyInstances({ include: ['license-key'] });
```

## Type Declarations

```ts
/**
 * List all license key instances.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.licenseKeyId] (Optional) The license key ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of license key instance objects ordered by `id`.
 */
declare function listLicenseKeyInstances(params?: ListLicenseKeyInstancesParams): Promise<FetchResponse<ListLicenseKeyInstances>>;
```

## Returns

Returns a paginated list of license key instance objects ordered by `id`.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListLicenseKeyInstances | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeyInstances/index.ts#L47-L51) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/licenseKeyInstances/types.ts#L36-L40) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/licenseKeyInstances/index.test.ts#L25-L117)
