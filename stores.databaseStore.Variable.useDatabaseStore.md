# Variable: useDatabaseStore

> `const` **useDatabaseStore**: `UseBoundStore`\<`StoreApi`\<[`DatabaseStore`](../wiki/stores.databaseStore.TypeAlias.DatabaseStore)\>\>

Defined in: [stores/databaseStore.ts:35](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/stores/databaseStore.ts#L35)

Zustand store for authenticated session: user payload, auth flag, and encryption key.

## Returns

Hook selectors and `getState()` for imperative access.

## Remarks

**Security:** `encryptionKey` grants full decrypt access—clear via `clearAuth()` on logout.
