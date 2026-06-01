# Function: isBiometricEnabled()

> **isBiometricEnabled**(): `boolean`

Defined in: [service/privacyService.ts:111](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/privacyService.ts#L111)

Whether biometric unlock is enabled in user preferences.

## Returns

`boolean`

Current value from the safe preferences store.

## Remarks

Reflects preference only; device capability is checked separately in biometricKeyStore.isBiometricUnlockAvailable.
