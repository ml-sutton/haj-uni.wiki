# Function: validateSafePreferences()

> **validateSafePreferences**(`data`): `object`

Defined in: [models/preferences.ts:58](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/models/preferences.ts#L58)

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
