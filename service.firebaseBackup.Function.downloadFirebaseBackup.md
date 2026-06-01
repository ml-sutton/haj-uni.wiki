# Function: downloadFirebaseBackup()

> **downloadFirebaseBackup**(): `Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

Defined in: [service/firebaseBackup.ts:74](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/firebaseBackup.ts#L74)

Downloads the user's cloud backup and restores local encrypted storage.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

Metadata including `updatedAt` from the restored document.

## Throws

When not signed in, no backup exists, or payload is missing/invalid.

## Remarks

**Security:** Replaces local encrypted data with cloud copy. Caller must re-unlock with PIN after import if session state was cleared.
