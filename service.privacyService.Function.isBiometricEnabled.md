# Function: isBiometricEnabled()

> **isBiometricEnabled**(): `boolean`

Defined in: [service/privacyService.ts:111](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/privacyService.ts#L111)

Whether biometric unlock is enabled in user preferences.

## Returns

`boolean`

Current value from the safe preferences store.

## Remarks

Reflects preference only; device capability is checked separately in biometricKeyStore.isBiometricUnlockAvailable.
