# Function: getEncryptionKeyWithBiometrics()

> **getEncryptionKeyWithBiometrics**(): `Promise`\<`string` \| `null`\>

Defined in: [service/biometricKeyStore.ts:82](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/biometricKeyStore.ts#L82)

Retrieves the biometric-protected session encryption key after user authentication.

## Returns

`Promise`\<`string` \| `null`\>

The hex key, or `null` if missing, cancelled, or read failed.

## Remarks

**Security:** Returns the same key as PIN unlock. Call only immediately before decrypting user data; clear in-memory copies on logout via [removeStoredEncryptionKey](removeStoredEncryptionKey.md).
