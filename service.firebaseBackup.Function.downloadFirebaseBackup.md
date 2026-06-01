# Function: downloadFirebaseBackup()

> **downloadFirebaseBackup**(): `Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

Defined in: [service/firebaseBackup.ts:74](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/firebaseBackup.ts#L74)

Downloads the user's cloud backup and restores local encrypted storage.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

Metadata including `updatedAt` from the restored document.

## Throws

When not signed in, no backup exists, or payload is missing/invalid.

## Remarks

**Security:** Replaces local encrypted data with cloud copy. Caller must re-unlock with PIN after import if session state was cleared.
