# Function: useQuickExitGyroscope()

> **useQuickExitGyroscope**(): `void`

Defined in: [hooks/useQuickExitGyroscope.ts:54](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/hooks/useQuickExitGyroscope.ts#L54)

Listens for a sharp phone jerk while authenticated and quick exit is enabled.

## Returns

`void`

Nothing; triggers [performQuickExitWithPanic](../wiki/service.privacyService.Function.performQuickExitWithPanic) and navigates to login on match.

## Remarks

**Privacy:** Panic path saves state (when quick exit is on) then force-closes the app. No-op on web or when logged out. Only runs while app state is `active`.
