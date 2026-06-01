# Function: removeStoredEncryptionKey()

> **removeStoredEncryptionKey**(): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:96](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/biometricKeyStore.ts#L96)

Deletes the biometric-protected encryption key from secure storage.

## Returns

`Promise`\<`void`\>

Resolves when deletion completes or the item was already absent.

## Remarks

Safe to call on logout or when the user disables biometric login.
