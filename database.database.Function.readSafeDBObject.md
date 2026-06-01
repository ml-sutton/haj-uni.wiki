# Function: readSafeDBObject()

> **readSafeDBObject**(): `Promise`\<\{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}\>

Defined in: [database/database.ts:433](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/database/database.ts#L433)

Reads and validates plaintext safe preferences from secure storage.

## Returns

`Promise`\<\{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}\>

SafePreferences.

## Throws

`"Safe database not found"` when the key is absent.

## Throws

Database parse or validation errors from [validateSafePreferences](../wiki/models.preferences.Function.validateSafePreferences).
