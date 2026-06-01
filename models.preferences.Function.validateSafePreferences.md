# Function: validateSafePreferences()

> **validateSafePreferences**(`data`): `object`

Defined in: [models/preferences.ts:58](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/models/preferences.ts#L58)

Parses and validates unknown input as [SafePreferences](../wiki/models.preferences.TypeAlias.SafePreferences).

## Parameters

### data

`unknown`

Raw JSON or object from the safe storage partition.

## Returns

`object`

Validated [SafePreferences](../wiki/models.preferences.TypeAlias.SafePreferences).

### biometricEnabled

> **biometricEnabled**: `boolean`

### discreteMode

> **discreteMode**: `boolean`

### notificationsEnabled

> **notificationsEnabled**: `boolean`

### quickExitEnabled

> **quickExitEnabled**: `boolean`

### selfDestructEnabled

> **selfDestructEnabled**: `boolean`

### silentMode

> **silentMode**: `boolean`

### theme

> **theme**: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`

## Throws

When validation fails.
