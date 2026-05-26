# Variable: useDatabaseStore

> `const` **useDatabaseStore**: `UseBoundStore`\<`StoreApi`\<[`DatabaseStore`](../type-aliases/DatabaseStore.md)\>\>

Defined in: [stores/databaseStore.ts:35](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/stores/databaseStore.ts#L35)

Zustand store for authenticated session: user payload, auth flag, and encryption key.

## Returns

Hook selectors and `getState()` for imperative access.

## Remarks

**Security:** `encryptionKey` grants full decrypt access—clear via `clearAuth()` on logout.
