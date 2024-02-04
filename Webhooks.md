# createWebhook

Create a webhook.

## Usage

```ts
import { type NewWebhook, type Webhook, createWebhook } from '@lemonsqueezy/lemonsqueezy.js';

const storeId = 123456;
const { statusCode, error, data } = await createWebhook(storeId, {
	url: 'https://google.com/webhooks',
	events: ['subscription_created', 'subscription_cancelled'],
	secret: 'SUBSCRIPTION_SECRET',
});
```

## Type Declarations

```ts
/**
 * Create a webhook.
 *
 * @param storeId The store id.
 * @param webhook a new webhook info.
 * @returns A webhook object.
 */
declare function createWebhook(storeId: number | string, webhook: NewWebhook): Promise<FetchResponse<Webhook>>;
```

## Returns

Returns a webhook object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Webhook | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/index.ts#L17-L45) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/types.ts#L54) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/webhooks/index.test.ts#L15-L64)

# updateWebhook

Update a webhook.

## Usage

```ts
import { type UpdateWebhook, type Webhook, updateWebhook } from '@lemonsqueezy/lemonsqueezy.js';

const webhookId = 456789;
const { statusCode, error, data } = await updateWebhook(webhookId, { url: 'https://google.com/webhooks2' });
```

## Type Declarations

```ts
/**
 * Update a webhook.
 *
 * @param webhookId The webhook id.
 * @param webhook The webhook info you want to update.
 * @returns A webhook object.
 */
declare function updateWebhook(webhookId: number | string, webhook: UpdateWebhook): Promise<FetchResponse<Webhook>>;
```

## Returns

Returns a webhook object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Webhook | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/index.ts#L69-L89) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/types.ts#L54) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/webhooks/index.test.ts#L66-L113)

# deleteWebhook

Delete a webhook with the given ID.

## Usage

```ts
import { deleteWebhook } from '@lemonsqueezy/lemonsqueezy.js';

const webhookId = 456789;
const { statusCode, error, data } = await deleteWebhook(webhookId);
```

## Type Declarations

```ts
/**
 * Delete a webhook.
 *
 * @param webhookId The webhook id.
 * @returns A `204` status code and `No Content` response on success.
 */
declare function deleteWebhook(webhookId: number | string): Promise<FetchResponse<null>>;
```

## Returns

Returns a status code `204` and `No Content` response on success.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/index.ts#L97-L103) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/webhooks/index.test.ts#L276-L291)

# getWebhook

Retrieves the webhook with the given ID.

## Usage

```ts
import { type Webhook, getWebhook } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await getWebhook();
```

With related resources:

```ts
import { type Webhook, type GetWebhookParams, getWebhook } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await getWebhook({ include: ['store'] });
```

## Type Declarations

```ts
/**
 * Retrieve a webhook.
 *
 * @param webhookId The given webhook id.
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A webhook object.
 */
declare function getWebhook(webhookId: number | string, params?: GetWebhookParams): Promise<FetchResponse<Webhook>>;
```

## Returns

Returns a webhook object.

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: Webhook | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/index.ts#L55-L60) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/types.ts#L54) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/webhooks/index.test.ts#L115-L187)

# listWebhooks

Returns a paginated list of webhooks.

## Usage

```ts
import { type ListWebhooks, listWebhooks } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listWebhooks();
```

With filter:

```ts
import { type ListWebhooks, type ListWebhooksParams, listWebhooks } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listWebhooks({ filter: { storeId: 123456 } });
```

With pagination:

```ts
import { type ListWebhooks, type ListWebhooksParams, listWebhooks } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listWebhooks({ page: { number: 1, size: 10 } });
```

With related resources:

```ts
import { type ListWebhooks, type ListWebhooksParams, listWebhooks } from '@lemonsqueezy/lemonsqueezy.js';

const { statusCode, error, data } = await listWebhooks({ include: ['store'] });
```

## Type Declarations

```ts
/**
 * List all webhooks.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.storeId] (Optional) Only return webhooks belonging to the store with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of webhook objects ordered by `created_at`.
 */
declare function listWebhooks(params?: ListWebhooksParams): Promise<FetchResponse<ListWebhooks>>;
```

## Returns

Returns a paginated list of subscription objects ordered by `created_at` (descending).

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: ListWebhooks | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/index.ts#L117-L121) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/webhooks/types.ts#L55) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/webhooks/index.test.ts#L189-L274)
