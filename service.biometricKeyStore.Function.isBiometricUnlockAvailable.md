# Function: isBiometricUnlockAvailable()

> **isBiometricUnlockAvailable**(): `Promise`\<`boolean`\>

Defined in: [service/biometricKeyStore.ts:28](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/biometricKeyStore.ts#L28)

Whether the device can store and retrieve the session encryption key behind biometrics.

## Returns

`Promise`\<`boolean`\>

`true` when biometric hardware and enrolled biometrics are available.

## Remarks

Does not reflect the user's in-app "biometric login" preference—only device capability.
While using AsyncStorage for secrets, the key is not hardware-gated at rest (see `git-issue.md`).
