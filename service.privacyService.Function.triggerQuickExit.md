# Function: triggerQuickExit()

> **triggerQuickExit**(`onExit`): `Promise`\<`boolean`\>

Defined in: [service/privacyService.ts:48](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/privacyService.ts#L48)

Runs quick exit when enabled, then invokes a navigation callback.

## Parameters

### onExit

() => `void`

Called after state is saved and cleared (e.g. `() => router.replace("/login")`).

## Returns

`Promise`\<`boolean`\>

`true` if quick exit ran; `false` if the feature is disabled.
