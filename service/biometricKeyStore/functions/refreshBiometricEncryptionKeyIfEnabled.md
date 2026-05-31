# Function: refreshBiometricEncryptionKeyIfEnabled()

> **refreshBiometricEncryptionKeyIfEnabled**(`hexKey`, `biometricEnabled`): `Promise`\<`void`\>

Defined in: [service/biometricKeyStore.ts:112](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/biometricKeyStore.ts#L112)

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
