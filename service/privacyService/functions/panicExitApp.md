# Function: panicExitApp()

> **panicExitApp**(): `void`

Defined in: [service/privacyService.ts:60](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/privacyService.ts#L60)

Force-closes the app after sensitive UI should already be hidden.

## Returns

`void`

## Remarks

**Privacy:** On Android calls `BackHandler.exitApp()`; on iOS throws to crash the process (Apple has no public exit API). No-op on web. Use only for explicit panic flows (e.g. gyro quick exit).
