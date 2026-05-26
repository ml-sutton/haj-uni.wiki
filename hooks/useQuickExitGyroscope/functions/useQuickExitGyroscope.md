# Function: useQuickExitGyroscope()

> **useQuickExitGyroscope**(): `void`

Defined in: [hooks/useQuickExitGyroscope.ts:54](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/hooks/useQuickExitGyroscope.ts#L54)

Listens for a sharp phone jerk while authenticated and quick exit is enabled.

## Returns

`void`

Nothing; triggers [performQuickExitWithPanic](../../../service/privacyService/functions/performQuickExitWithPanic.md) and navigates to login on match.

## Remarks

**Privacy:** Panic path saves state (when quick exit is on) then force-closes the app. No-op on web or when logged out. Only runs while app state is `active`.
