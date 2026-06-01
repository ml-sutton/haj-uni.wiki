# Function: useQuickExitGyroscope()

> **useQuickExitGyroscope**(): `void`

Defined in: [hooks/useQuickExitGyroscope.ts:54](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/hooks/useQuickExitGyroscope.ts#L54)

Listens for a sharp phone jerk while authenticated and quick exit is enabled.

## Returns

`void`

Nothing; triggers [performQuickExitWithPanic](../wiki/service.privacyService.Function.performQuickExitWithPanic) and navigates to login on match.

## Remarks

**Privacy:** Panic path saves state (when quick exit is on) then force-closes the app. No-op on web or when logged out. Only runs while app state is `active`.
