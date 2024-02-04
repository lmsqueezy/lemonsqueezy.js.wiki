# activateLicense

Activate a license key and receive an instance ID in return.

## Usage

```ts
import { type ActivateLicense, activateLicense } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKey = '38b1460a-5104-4067-a91d-77b872934d51';
const { statusCode, error, data } = await activateLicense(licenseKey, 'Test');
```

## Type Declarations

```ts
/**
 * Activate a license key.
 *
 * @param licenseKey The license key.
 * @param instanceName A label for the new instance to identify it in Lemon Squeezy.
 * @returns A response object containing `activated`, `error`, `license_key`, `instance`, `meta`.
 */
declare function activateLicense(licenseKey: string, instanceName: string): Promise<FetchResponse<ActivateLicense>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ActivateLicense | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/index.ts#L11-L21) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/types.ts#L36-L38) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/license/index.test.ts#L21-L159)

# validateLicense

Validate a license key or license key instance.

## Usage

```ts
import { type ValidateLicense, validateLicense } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKey = '38b1460a-5104-4067-a91d-77b872934d51';
const { statusCode, error, data } = await validateLicense(licenseKey);
```

With the optional `instanceId`:

```ts
import { type ValidateLicense, validateLicense } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKey = '38b1460a-5104-4067-a91d-77b872934d51';
const instanceId = '47596ad9-a811-4ebf-ac8a-03fc7b6d2a17';
const { statusCode, error, data } = await validateLicense(licenseKey, instanceId);
```

## Type Declarations

```ts
/**
 * Validate a license key or license key instance.
 *
 * @param licenseKey The license key.
 * @param [instanceId] (Optional) If included, validate a license key instance, otherwise a license key. If no `instance_id` is provided, the response will contain "instance": `null`.
 * @returns A response object containing `valid`, `error`, `license_key`, `instance`, `meta`.
 */
declare function validateLicense(licenseKey: string, instanceId?: string): Promise<FetchResponse<ValidateLicense>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ValidateLicense | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/index.ts#L30-L43) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/types.ts#L39-L41) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/license/index.test.ts#L161-L339)

# deactivateLicense

Deactivate a license key instance.

## Usage

```ts
import { type DeactivateLicense, deactivateLicense } from '@lemonsqueezy/lemonsqueezy.js';

const licenseKey = '38b1460a-5104-4067-a91d-77b872934d51';
const instanceId = '47596ad9-a811-4ebf-ac8a-03fc7b6d2a17';
const { statusCode, error, data } = await deactivateLicense(licenseKey, instanceId);
```

## Type Declarations

```ts
/**
 * Deactivate a license key instance.
 *
 * @param licenseKey The license key.
 * @param instanceId The instance ID returned when activating a license key.
 * @returns A response object containing `deactivated`, `error`, `license_key`, `meta`.
 */
declare function deactivateLicense(licenseKey: string, instanceId: string): Promise<FetchResponse<DeactivateLicense>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: DeactivateLicense | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/index.ts#L52-L65) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/license/types.ts#L42-L44) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/license/index.test.ts#L341-L472)
