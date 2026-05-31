# Function: getFirebaseBackupMetadata()

> **getFirebaseBackupMetadata**(): `Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

Defined in: [service/firebaseBackup.ts:97](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/firebaseBackup.ts#L97)

Reads cloud backup metadata without downloading or applying the payload.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

`{ updatedAt: null }` when no backup document exists.

## Throws

When Firebase is not configured or the user is signed out.
