# Function: saveEncryptionKeyForBiometrics()

> **saveEncryptionKeyForBiometrics**(`hexKey`): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:72](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/biometricKeyStore.ts#L72)

Stores the hex-encoded session encryption key in the OS keychain/keystore, gated by biometrics.

## Parameters

### hexKey

`string`

Session key derived from PIN (same key used for encrypted DB access).

## Returns

`Promise`\<`void`\>

Resolves when the key is written.

## Throws

When SecureStore write fails (e.g. user cancels biometric prompt).

## Remarks

**Security:** This stores the full encryption key. Anyone who can pass device biometrics can decrypt local data. Never log or transmit `hexKey`.
