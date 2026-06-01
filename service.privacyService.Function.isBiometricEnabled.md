# Function: isBiometricEnabled()

> **isBiometricEnabled**(): `boolean`

Defined in: [service/privacyService.ts:111](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/privacyService.ts#L111)

Whether biometric unlock is enabled in user preferences.

## Returns

`boolean`

Current value from the safe preferences store.

## Remarks

Reflects preference only; device capability is checked separately in biometricKeyStore.isBiometricUnlockAvailable.
