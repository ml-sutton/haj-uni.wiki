# Function: readSafeDBObject()

> **readSafeDBObject**(): `Promise`\<\{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}\>

Defined in: [database/database.ts:433](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/database/database.ts#L433)

Reads and validates plaintext safe preferences from secure storage.

## Returns

`Promise`\<\{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}\>

SafePreferences.

## Throws

`"Safe database not found"` when the key is absent.

## Throws

Database parse or validation errors from [validateSafePreferences](../wiki/models.preferences.Function.validateSafePreferences).
