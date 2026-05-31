# Type Alias: SafePreferencesStore

> **SafePreferencesStore** = `object`

Defined in: [stores/safePreferencesStore.ts:12](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L12)

Zustand state for non-encrypted app preferences.

## Properties

### biometricEnabled

> **biometricEnabled**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"biometricEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:20](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L20)

***

### discreteMode

> **discreteMode**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"discreteMode"`\]

Defined in: [stores/safePreferencesStore.ts:15](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L15)

***

### hydrateFromDb

> **hydrateFromDb**: () => `Promise`\<`void`\>

Defined in: [stores/safePreferencesStore.ts:26](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L26)

Loads from DB into store. Call once when (tabs) mount. Keeps defaults on error.

#### Returns

`Promise`\<`void`\>

***

### notificationsEnabled

> **notificationsEnabled**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"notificationsEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:19](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L19)

***

### quickExitEnabled

> **quickExitEnabled**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"quickExitEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:17](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L17)

***

### resetToDefaults

> **resetToDefaults**: () => `void`

Defined in: [stores/safePreferencesStore.ts:28](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L28)

Resets to defaults in memory only (e.g. after clearAllData). Does not write to DB.

#### Returns

`void`

***

### selfDestructEnabled

> **selfDestructEnabled**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"selfDestructEnabled"`\]

Defined in: [stores/safePreferencesStore.ts:16](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L16)

***

### setSafePreferences

> **setSafePreferences**: (`prefs`) => `void`

Defined in: [stores/safePreferencesStore.ts:22](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L22)

Replaces all fields and persists to DB.

#### Parameters

##### prefs

[`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)

#### Returns

`void`

***

### silentMode

> **silentMode**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"silentMode"`\]

Defined in: [stores/safePreferencesStore.ts:18](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L18)

***

### theme

> **theme**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\[`"theme"`\]

Defined in: [stores/safePreferencesStore.ts:14](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L14)

All safe preference fields; source of truth while tabs are active.

***

### updateSafePreferences

> **updateSafePreferences**: (`patch`) => `void`

Defined in: [stores/safePreferencesStore.ts:24](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/safePreferencesStore.ts#L24)

Merges a partial update and persists to DB.

#### Parameters

##### patch

`Partial`\<[`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)\>

#### Returns

`void`
