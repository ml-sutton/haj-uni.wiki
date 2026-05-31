# Function: cancelDoseRemindersForDoseIds()

> **cancelDoseRemindersForDoseIds**(`doseIds`): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:143](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L143)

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
