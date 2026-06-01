# Function: persistStoreToDatabase()

> **persistStoreToDatabase**(): `Promise`\<`void`\>

Defined in: [stores/databaseStore.ts:51](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/stores/databaseStore.ts#L51)

Writes the current in-memory `user` to the encrypted local database.

## Returns

`Promise`\<`void`\>

Resolves when persisted or immediately if `encryptionKey` or `user` is missing.

## Remarks

Intended for the sync layer only (useStoreSync, quick exit)—not for arbitrary UI calls.
