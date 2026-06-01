# Function: refreshBiometricEncryptionKeyIfEnabled()

> **refreshBiometricEncryptionKeyIfEnabled**(`hexKey`, `biometricEnabled`): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:98](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/biometricKeyStore.ts#L98)

Re-saves the session encryption key for biometrics after a successful PIN unlock.

## Parameters

### hexKey

`string`

Current session encryption key.

### biometricEnabled

`boolean`

User preference from safe preferences.

## Returns

`Promise`\<`void`\>

Resolves when done; failures are swallowed (PIN login already succeeded).

## Remarks

Best-effort refresh so biometric unlock stays in sync with the latest PIN-derived key.
