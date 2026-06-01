# Function: uploadFirebaseBackup()

> **uploadFirebaseBackup**(): `Promise`\<`void`\>

Defined in: [service/firebaseBackup.ts:53](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/firebaseBackup.ts#L53)

Uploads the local encrypted database blob to Firestore for the signed-in user.

## Returns

`Promise`\<`void`\>

Resolves when the backup document is written.

## Throws

When Firebase is not configured, the user is signed out, or export/read fails.

## Remarks

**Security:** Only ciphertext is uploaded—the cloud never receives the PIN or raw encryption key. Firebase account compromise still exposes encrypted backup bytes.
