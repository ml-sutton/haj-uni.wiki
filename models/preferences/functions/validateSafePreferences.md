# Function: validateSafePreferences()

> **validateSafePreferences**(`data`): `object`

Defined in: [models/preferences.ts:58](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/preferences.ts#L58)

Parses and validates unknown input as [SafePreferences](../type-aliases/SafePreferences.md).

## Parameters

### data

`unknown`

Raw JSON or object from the safe storage partition.

## Returns

`object`

Validated [SafePreferences](../type-aliases/SafePreferences.md).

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
