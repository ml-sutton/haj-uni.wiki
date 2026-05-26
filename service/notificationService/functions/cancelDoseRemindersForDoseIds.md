# Function: cancelDoseRemindersForDoseIds()

> **cancelDoseRemindersForDoseIds**(`doseIds`): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:143](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/notificationService.ts#L143)

Cancels reminders for specific dose instance ids.

## Parameters

### doseIds

`string`[]

Dose `id` values used when scheduling (`{id}-5min`, `{id}-ontime`).

## Returns

`Promise`\<`void`\>

Resolves when each pair of identifiers is cancelled.

## Remarks

Call after deleting or rescheduling doses so stale alarms do not fire.
