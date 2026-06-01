# Function: persistStoreToDatabase()

> **persistStoreToDatabase**(): `Promise`\<`void`\>

Defined in: [stores/databaseStore.ts:51](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/stores/databaseStore.ts#L51)

Writes the current in-memory `user` to the encrypted local database.

## Returns

`Promise`\<`void`\>

Resolves when persisted or immediately if `encryptionKey` or `user` is missing.

## Remarks

Intended for the sync layer only (useStoreSync, quick exit)—not for arbitrary UI calls.
