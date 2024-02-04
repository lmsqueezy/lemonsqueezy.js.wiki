# getAuthenticatedUser

Retrieves the currently authenticated user.

## Usage

```ts
import { type User, getAuthenticatedUser } from '@lemonsqueezy/lemonsqueezy.js';

const { error, data, statusCode } = await getAuthenticatedUser();
```

## Type Declarations

```ts
/**
 * Retrieve the authenticated user.
 *
 * @returns A user object.
 */
declare function getAuthenticatedUser(): Promise<FetchResponse<User>>;
```

## Returns

```ts
{
	statusCode: number | null;
	error: Error | null;
	data: User | null;
}
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/users/index.ts) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/users/types.ts) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/users/index.test.ts)
