# Function: panicExitApp()

> **panicExitApp**(): `void`

Defined in: [service/privacyService.ts:60](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/privacyService.ts#L60)

Force-closes the app after sensitive UI should already be hidden.

## Returns

`void`

## Remarks

**Privacy:** On Android calls `BackHandler.exitApp()`; on iOS throws to crash the process (Apple has no public exit API). No-op on web. Use only for explicit panic flows (e.g. gyro quick exit).
