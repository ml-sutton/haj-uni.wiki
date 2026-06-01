# Function: isBiometricUnlockAvailable()

> **isBiometricUnlockAvailable**(): `Promise`\<`boolean`\>

Defined in: [service/biometricKeyStore.ts:37](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/biometricKeyStore.ts#L37)

Whether the device can store and retrieve the session encryption key behind biometrics.

## Returns

`Promise`\<`boolean`\>

`true` when SecureStore, biometric hardware, and enrolled biometrics are all available.

## Remarks

Does not reflect the user's in-app "biometric login" preference—only device capability.
