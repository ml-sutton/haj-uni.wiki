# Function: getFirebaseBackupMetadata()

> **getFirebaseBackupMetadata**(): `Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

Defined in: [service/firebaseBackup.ts:97](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/firebaseBackup.ts#L97)

Reads cloud backup metadata without downloading or applying the payload.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../wiki/service.firebaseBackup.TypeAlias.FirebaseBackupMetadata)\>

`{ updatedAt: null }` when no backup document exists.

## Throws

When Firebase is not configured or the user is signed out.
