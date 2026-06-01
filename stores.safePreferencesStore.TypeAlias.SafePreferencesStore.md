# Type Alias: SafePreferencesStore

> **SafePreferencesStore** = `object`

Defined in: [stores/safePreferencesStore.ts:12](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L12)

Zustand state for non-encrypted app preferences.

## Properties

### biometricEnabled

> **biometricEnabled**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"biometricEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:20](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L20)

***

### discreteMode

> **discreteMode**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"discreteMode"`\]

Defined in: [stores/safePreferencesStore.ts:15](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L15)

***

### hydrateFromDb

> **hydrateFromDb**: () => `Promise`\<`void`\>

Defined in: [stores/safePreferencesStore.ts:26](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L26)

Loads from DB into store. Call once when (tabs) mount. Keeps defaults on error.

#### Returns

`Promise`\<`void`\>

***

### notificationsEnabled

> **notificationsEnabled**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"notificationsEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:19](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L19)

***

### quickExitEnabled

> **quickExitEnabled**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"quickExitEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:17](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L17)

***

### resetToDefaults

> **resetToDefaults**: () => `void`

Defined in: [stores/safePreferencesStore.ts:28](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L28)

Resets to defaults in memory only (e.g. after clearAllData). Does not write to DB.

#### Returns

`void`

***

### selfDestructEnabled

> **selfDestructEnabled**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"selfDestructEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:16](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L16)

***

### setSafePreferences

> **setSafePreferences**: (`prefs`) => `void`

Defined in: [stores/safePreferencesStore.ts:22](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L22)

Replaces all fields and persists to DB.

#### Parameters

##### prefs

[`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)

#### Returns

`void`

***

### silentMode

> **silentMode**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"silentMode"`\]

Defined in: [stores/safePreferencesStore.ts:18](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L18)

***

### theme

> **theme**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\[`"theme"`\]

Defined in: [stores/safePreferencesStore.ts:14](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L14)

All safe preference fields; source of truth while tabs are active.

***

### updateSafePreferences

> **updateSafePreferences**: (`patch`) => `void`

Defined in: [stores/safePreferencesStore.ts:24](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/stores/safePreferencesStore.ts#L24)

Merges a partial update and persists to DB.

#### Parameters

##### patch

`Partial`\<[`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)\>

#### Returns

`void`
