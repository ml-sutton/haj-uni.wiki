# Function: panicExitApp()

> **panicExitApp**(): `void`

Defined in: [service/privacyService.ts:60](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/privacyService.ts#L60)

Force-closes the app after sensitive UI should already be hidden.

## Returns

`void`

## Remarks

**Privacy:** On Android calls `BackHandler.exitApp()`; on iOS throws to crash the process (Apple has no public exit API). No-op on web. Use only for explicit panic flows (e.g. gyro quick exit).
