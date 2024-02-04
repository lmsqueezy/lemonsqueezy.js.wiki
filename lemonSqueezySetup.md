# lemonSqueezySetup

Initialization configuration.

> Only three functions (`activateLicense`,`validateLicense`,`deactivateLicense`) operate without requiring an **API key**. To use other functions, you must employ `lemonSqueezySetup` to configure the `apiKey` before utilization.

> Create a new API key: https://app.lemonsqueezy.com/settings/api.

## Usage

### Configure the API Key

```ts
import { lemonSqueezySetup } from '@lemonsqueezy/lemonsqueezy.js';

lemonSqueezySetup({
	apiKey: 'Your Lemon Squeezy API Key',
});
```

### Configure the global fetch response error handling method:

```ts
import { lemonSqueezySetup } from '@lemonsqueezy/lemonsqueezy.js';

lemonSqueezySetup({
	apiKey: import.meta.env.LEMON_SQUEEZY_API_KEY,
	onError(error) {
		console.log(error);
	},
});
```

## Type Declarations

```ts
type Config = {
	/**
	 * `Lemon Squeezy` API Key
	 */
	apiKey?: string;
	/**
	 * Fires after a fetch response error
	 *
	 * @param error Error
	 * @returns void
	 */
	onError?: (error: Error) => void;
};

/**
 * Lemon squeezy setup.
 *
 * @param config The config.
 * @returns User configuration.
 */
declare function lemonSqueezySetup(config: Config): Config;
```

## Source

[Source](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/internal/setup/index.ts) ~ [Type](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/src/internal/setup/types.ts) ~ [Test](https://github.com/lmsqueezy/lemonsqueezy.js/blob/c048b262fb7ff9604a321c7aaeaff6d27faa8b8c/test/internal/configure.test.ts)
