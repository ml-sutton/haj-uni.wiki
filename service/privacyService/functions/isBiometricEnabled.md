# Function: isBiometricEnabled()

> **isBiometricEnabled**(): `boolean`

Defined in: [service/privacyService.ts:111](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/privacyService.ts#L111)

Whether biometric unlock is enabled in user preferences.

## Returns

`boolean`

Current value from the safe preferences store.

## Remarks

Reflects preference only; device capability is checked separately in biometricKeyStore.isBiometricUnlockAvailable.
