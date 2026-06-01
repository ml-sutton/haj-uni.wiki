# Function: removeStoredEncryptionKey()

> **removeStoredEncryptionKey**(): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:96](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/biometricKeyStore.ts#L96)

Deletes the biometric-protected encryption key from secure storage.

## Returns

`Promise`\<`void`\>

Resolves when deletion completes or the item was already absent.

## Remarks

Safe to call on logout or when the user disables biometric login.
