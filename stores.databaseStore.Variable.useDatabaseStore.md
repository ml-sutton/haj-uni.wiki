# Variable: useDatabaseStore

> `const` **useDatabaseStore**: `UseBoundStore`\<`StoreApi`\<[`DatabaseStore`](../wiki/stores.databaseStore.TypeAlias.DatabaseStore)\>\>

Defined in: [stores/databaseStore.ts:35](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/stores/databaseStore.ts#L35)

Zustand store for authenticated session: user payload, auth flag, and encryption key.

## Returns

Hook selectors and `getState()` for imperative access.

## Remarks

**Security:** `encryptionKey` grants full decrypt access—clear via `clearAuth()` on logout.
