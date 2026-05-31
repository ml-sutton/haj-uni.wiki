# Function: persistStoreToDatabase()

> **persistStoreToDatabase**(): `Promise`\<`void`\>

Defined in: [stores/databaseStore.ts:51](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/stores/databaseStore.ts#L51)

Writes the current in-memory `user` to the encrypted local database.

## Returns

`Promise`\<`void`\>

Resolves when persisted or immediately if `encryptionKey` or `user` is missing.

## Remarks

Intended for the sync layer only (useStoreSync, quick exit)—not for arbitrary UI calls.
