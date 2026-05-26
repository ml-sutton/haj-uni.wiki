# Function: isBiometricUnlockAvailable()

> **isBiometricUnlockAvailable**(): `Promise`\<`boolean`\>

Defined in: [service/biometricKeyStore.ts:37](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/biometricKeyStore.ts#L37)

Whether the device can store and retrieve the session encryption key behind biometrics.

## Returns

`Promise`\<`boolean`\>

`true` when SecureStore, biometric hardware, and enrolled biometrics are all available.

## Remarks

Does not reflect the user's in-app "biometric login" preference—only device capability.
