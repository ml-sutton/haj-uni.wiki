# Function: isBiometricUnlockAvailable()

> **isBiometricUnlockAvailable**(): `Promise`\<`boolean`\>

Defined in: [service/biometricKeyStore.ts:37](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/biometricKeyStore.ts#L37)

Whether the device can store and retrieve the session encryption key behind biometrics.

## Returns

`Promise`\<`boolean`\>

`true` when SecureStore, biometric hardware, and enrolled biometrics are all available.

## Remarks

Does not reflect the user's in-app "biometric login" preference—only device capability.
