# Function: useQuickExitGyroscope()

> **useQuickExitGyroscope**(): `void`

Defined in: [hooks/useQuickExitGyroscope.ts:54](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/hooks/useQuickExitGyroscope.ts#L54)

Listens for a sharp phone jerk while authenticated and quick exit is enabled.

## Returns

`void`

Nothing; triggers [performQuickExitWithPanic](../../../service/privacyService/functions/performQuickExitWithPanic.md) and navigates to login on match.

## Remarks

**Privacy:** Panic path saves state (when quick exit is on) then force-closes the app. No-op on web or when logged out. Only runs while app state is `active`.
