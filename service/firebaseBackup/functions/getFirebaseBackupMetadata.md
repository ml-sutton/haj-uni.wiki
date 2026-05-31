# Function: getFirebaseBackupMetadata()

> **getFirebaseBackupMetadata**(): `Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

Defined in: [service/firebaseBackup.ts:97](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/firebaseBackup.ts#L97)

Reads cloud backup metadata without downloading or applying the payload.

## Returns

`Promise`\<[`FirebaseBackupMetadata`](../type-aliases/FirebaseBackupMetadata.md)\>

`{ updatedAt: null }` when no backup document exists.

## Throws

When Firebase is not configured or the user is signed out.
