# Function: downloadFirebaseBackup()

> **downloadFirebaseBackup**(): `Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

Defined in: [service/firebaseBackup.ts:74](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/firebaseBackup.ts#L74)

Downloads the user's cloud backup and restores local encrypted storage.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

Metadata including `updatedAt` from the restored document.

## Throws

When not signed in, no backup exists, or payload is missing/invalid.

## Remarks

**Security:** Replaces local encrypted data with cloud copy. Caller must re-unlock with PIN after import if session state was cleared.
