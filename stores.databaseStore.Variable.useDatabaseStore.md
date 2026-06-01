# Variable: useDatabaseStore

> `const` **useDatabaseStore**: `UseBoundStore`\<`StoreApi`\<[`DatabaseStore`](../wiki/stores.databaseStore.TypeAlias.DatabaseStore)\>\>

Defined in: [stores/databaseStore.ts:35](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/stores/databaseStore.ts#L35)

Zustand store for authenticated session: user payload, auth flag, and encryption key.

## Returns

Hook selectors and `getState()` for imperative access.

## Remarks

**Security:** `encryptionKey` grants full decrypt access—clear via `clearAuth()` on logout.
