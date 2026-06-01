# Function: useQuickExitGyroscope()

> **useQuickExitGyroscope**(): `void`

Defined in: [hooks/useQuickExitGyroscope.ts:54](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/hooks/useQuickExitGyroscope.ts#L54)

Listens for a sharp phone jerk while authenticated and quick exit is enabled.

## Returns

`void`

Nothing; triggers [performQuickExitWithPanic](../wiki/service.privacyService.Function.performQuickExitWithPanic) and navigates to login on match.

## Remarks

**Privacy:** Panic path saves state (when quick exit is on) then force-closes the app. No-op on web or when logged out. Only runs while app state is `active`.
