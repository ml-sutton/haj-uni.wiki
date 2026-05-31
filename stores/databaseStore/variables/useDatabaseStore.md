# Variable: useDatabaseStore

> `const` **useDatabaseStore**: `UseBoundStore`\<`StoreApi`\<[`DatabaseStore`](../type-aliases/DatabaseStore.md)\>\>

Defined in: [stores/databaseStore.ts:35](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/stores/databaseStore.ts#L35)

Zustand store for authenticated session: user payload, auth flag, and encryption key.

## Returns

Hook selectors and `getState()` for imperative access.

## Remarks

**Security:** `encryptionKey` grants full decrypt access—clear via `clearAuth()` on logout.
