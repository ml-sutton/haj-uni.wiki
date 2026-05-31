# Function: isBiometricUnlockAvailable()

> **isBiometricUnlockAvailable**(): `Promise`\<`boolean`\>

Defined in: [service/biometricKeyStore.ts:37](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/biometricKeyStore.ts#L37)

Whether the device can store and retrieve the session encryption key behind biometrics.

## Returns

`Promise`\<`boolean`\>

`true` when SecureStore, biometric hardware, and enrolled biometrics are all available.

## Remarks

Does not reflect the user's in-app "biometric login" preference—only device capability.
