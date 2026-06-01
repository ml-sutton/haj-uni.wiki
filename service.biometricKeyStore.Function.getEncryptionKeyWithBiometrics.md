# Function: getEncryptionKeyWithBiometrics()

> **getEncryptionKeyWithBiometrics**(): `Promise`\<`string` \| `null`\>

Defined in: [service/biometricKeyStore.ts:82](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/biometricKeyStore.ts#L82)

Retrieves the biometric-protected session encryption key after user authentication.

## Returns

`Promise`\<`string` \| `null`\>

The hex key, or `null` if missing, cancelled, or read failed.

## Remarks

**Security:** Returns the same key as PIN unlock. Call only immediately before decrypting user data; clear in-memory copies on logout via [removeStoredEncryptionKey](../wiki/service.biometricKeyStore.Function.removeStoredEncryptionKey).
