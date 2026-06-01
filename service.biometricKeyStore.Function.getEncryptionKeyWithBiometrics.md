# Function: getEncryptionKeyWithBiometrics()

> **getEncryptionKeyWithBiometrics**(): `Promise`\<`string` \| `null`\>

Defined in: [service/biometricKeyStore.ts:72](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/biometricKeyStore.ts#L72)

Retrieves the session encryption key stored for biometric unlock.

## Returns

`Promise`\<`string` \| `null`\>

The hex key, or `null` if missing or read failed.

## Remarks

Call only immediately before decrypting user data; clear on logout via
[removeStoredEncryptionKey](../wiki/service.biometricKeyStore.Function.removeStoredEncryptionKey).
