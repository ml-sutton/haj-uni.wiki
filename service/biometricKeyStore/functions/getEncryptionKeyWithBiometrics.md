# Function: getEncryptionKeyWithBiometrics()

> **getEncryptionKeyWithBiometrics**(): `Promise`\<`string` \| `null`\>

Defined in: [service/biometricKeyStore.ts:82](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/biometricKeyStore.ts#L82)

Retrieves the biometric-protected session encryption key after user authentication.

## Returns

`Promise`\<`string` \| `null`\>

The hex key, or `null` if missing, cancelled, or read failed.

## Remarks

**Security:** Returns the same key as PIN unlock. Call only immediately before decrypting user data; clear in-memory copies on logout via [removeStoredEncryptionKey](removeStoredEncryptionKey.md).
