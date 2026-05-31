# Function: getSafePreferences()

> **getSafePreferences**(): `object`

Defined in: [stores/safePreferencesStore.ts:83](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/stores/safePreferencesStore.ts#L83)

Snapshot of current safe preferences outside React components.

## Returns

`object`

Plain `SafePreferences` object from the latest store state.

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

## Remarks

Used by privacy helpers and services that cannot call hooks.
