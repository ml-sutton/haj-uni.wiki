# Function: isBiometricEnabled()

> **isBiometricEnabled**(): `boolean`

Defined in: [service/privacyService.ts:111](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/privacyService.ts#L111)

Whether biometric unlock is enabled in user preferences.

## Returns

`boolean`

Current value from the safe preferences store.

## Remarks

Reflects preference only; device capability is checked separately in biometricKeyStore.isBiometricUnlockAvailable.
