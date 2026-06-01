# Function: saveEncryptionKeyForBiometrics()

> **saveEncryptionKeyForBiometrics**(`hexKey`): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:61](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/biometricKeyStore.ts#L61)

Stores the hex-encoded session encryption key for biometric unlock.

## Parameters

### hexKey

`string`

Session key derived from PIN (same key used for encrypted DB access).

## Returns

`Promise`\<`void`\>

Resolves when the key is written.

## Remarks

**Security:** With AsyncStorage backend, the key is not in the hardware keystore.
Never log or transmit `hexKey`.
