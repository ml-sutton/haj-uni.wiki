# Function: performQuickExitWithPanic()

> **performQuickExitWithPanic**(`onExit`): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:73](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/privacyService.ts#L73)

Attempts quick exit (when enabled), navigates away, then force-closes the app.

## Parameters

### onExit

() => `void`

Navigation callback (e.g. replace login route).

## Returns

`Promise`\<`void`\>

Resolves after quick exit attempt; app may terminate immediately after via [panicExitApp](panicExitApp.md).

## Remarks

If quick exit is disabled, still calls [panicExitApp](panicExitApp.md) without saving—intentional panic behavior.
