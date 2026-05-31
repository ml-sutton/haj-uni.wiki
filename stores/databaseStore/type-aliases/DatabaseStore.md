# Type Alias: DatabaseStore

> **DatabaseStore** = `object`

Defined in: [stores/databaseStore.ts:12](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L12)

Zustand state and actions for the encrypted user session.

## Properties

### clearAuth

> **clearAuth**: () => `void`

Defined in: [stores/databaseStore.ts:26](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L26)

Clears auth flag, session key, and in-memory user (logout / quick exit).

#### Returns

`void`

***

### encryptionKey

> **encryptionKey**: `string` \| `null`

Defined in: [stores/databaseStore.ts:18](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L18)

Session encryption key (derived from PIN). Used for encrypt/decrypt of `user`.

***

### isAuthed

> **isAuthed**: `boolean`

Defined in: [stores/databaseStore.ts:16](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L16)

Whether the user has an active session (unlocked).

***

### setEncryptionKey

> **setEncryptionKey**: (`encryptionKey`) => `void`

Defined in: [stores/databaseStore.ts:24](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L24)

Sets or clears the session encryption key.

#### Parameters

##### encryptionKey

`string` \| `null`

#### Returns

`void`

***

### setIsAuthed

> **setIsAuthed**: (`isAuthed`) => `void`

Defined in: [stores/databaseStore.ts:22](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L22)

Sets authenticated flag without changing key or user.

#### Parameters

##### isAuthed

`boolean`

#### Returns

`void`

***

### setUser

> **setUser**: (`user`) => `void`

Defined in: [stores/databaseStore.ts:20](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L20)

Replaces in-memory user (e.g. after edits in tabs).

#### Parameters

##### user

[`User`](../../../models/user/type-aliases/User.md) \| `null`

#### Returns

`void`

***

### user

> **user**: [`User`](../../../models/user/type-aliases/User.md) \| `null`

Defined in: [stores/databaseStore.ts:14](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L14)

Encrypted user data. Source of truth for (tabs); synced to DB periodically and on blur.
