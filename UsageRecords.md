# createUsageRecord

Create a usage record.

## Usage

```ts
import { type NewUsageRecord, type UsageRecord, createUsageRecord } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await createUsageRecord({ quantity: 10, subscriptionItemId: 234567 });
```

## Type Declarations

```ts
/**
 * Create a usage record.
 *
 * @param usageRecord (Required) New usage record info.
 * @param usageRecord.quantity (Required) A positive integer representing the usage to be reported.
 * @param usageRecord.action (Optional) The type of record. `increment` or `set`. Defaults to `increment` if omitted.
 * @param usageRecord.subscriptionItemId (Required) The subscription item this usage record belongs to.
 * @returns A usage record object.
 */
declare function createUsageRecord(usageRecord: NewUsageRecord): Promise<FetchResponse<UsageRecord>>;
```

## Returns

Returns a usage record object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: UsageRecord | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/index.ts#L52-L75) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/types.ts#L56) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/usageRecords/index.test.ts#L22-L101)

# getUsageRecord

Retrieves the usage record with the given ID.

## Usage

```ts
import { type UsageRecord, getUsageRecord } from '@lemonsqueezy/lemonsqueezy.js';

const usageRecordId = 345678;
const { statusCode, error, data } = await getUsageRecord(usageRecordId);
```

With related resources:

```ts
import { type UsageRecord, type GetUsageRecordParams, getUsageRecord } from '@lemonsqueezy/lemonsqueezy.js';

const usageRecordId = 345678;
const { statusCode, error, data } = await getUsageRecord(usageRecordId, { include: ['subscription-item'] });
```

## Type Declarations

```ts
/**
 * Retrieve a usage record.
 *
 * @param usageRecordId The usage record id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A usage record object.
 */
declare function getUsageRecord(usageRecordId: number | string, params?: GetUsageRecordParams): Promise<FetchResponse<UsageRecord>>;
```

## Returns

Returns a usage record object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: UsageRecord | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/index.ts#L18-L23) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/types.ts#L56) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/usageRecords/index.test.ts#L193-L257)

# listUsageRecords

Returns a paginated list of usage records.

## Usage

```ts
import { type ListUsageRecords, listSubscriptions } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listUsageRecords();
```

With filter:

```ts
import { type ListUsageRecords, type ListUsageRecordsParams, listUsageRecords } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listUsageRecords({ filter: { subscriptionItemId: 345678 } });
```

With pagination:

```ts
import { type ListUsageRecords, type ListUsageRecordsParams, listUsageRecords } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listUsageRecords({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListUsageRecords, type ListUsageRecordsParams, listUsageRecords } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listUsageRecords({ include: ['subscription-item'] });
```

## Type Declarations

```ts
/**
 * List all usage records.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.subscriptionItemId] (Optional) Only return usage records belonging to the subscription item with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of usage record objects ordered by `created_at` (descending).
 */
declare function listUsageRecords(params?: ListUsageRecordsParams): Promise<FetchResponse<ListUsageRecords>>;
```

## Returns

Returns a paginated list of usage record objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListUsageRecords | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/index.ts#L37-L41) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/usageRecords/types.ts#L57-L61) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/usageRecords/index.test.ts#L103-L191)
