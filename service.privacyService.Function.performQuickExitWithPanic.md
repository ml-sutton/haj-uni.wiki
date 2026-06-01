# Function: performQuickExitWithPanic()

> **performQuickExitWithPanic**(`onExit`): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:73](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/privacyService.ts#L73)

Attempts quick exit (when enabled), navigates away, then force-closes the app.

## Parameters

### onExit

() => `void`

Navigation callback (e.g. replace login route).

## Returns

`Promise`\<`void`\>

Resolves after quick exit attempt; app may terminate immediately after via [panicExitApp](../wiki/service.privacyService.Function.panicExitApp).

## Remarks

If quick exit is disabled, still calls [panicExitApp](../wiki/service.privacyService.Function.panicExitApp) without saving—intentional panic behavior.
