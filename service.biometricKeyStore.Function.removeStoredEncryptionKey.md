# Function: removeStoredEncryptionKey()

> **removeStoredEncryptionKey**(): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:86](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/biometricKeyStore.ts#L86)

Deletes the biometric-protected encryption key from storage.

## Returns

`Promise`\<`void`\>

Resolves when deletion completes or the item was already absent.

## Remarks

Safe to call on logout or when the user disables biometric login.
