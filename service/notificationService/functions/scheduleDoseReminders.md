# Function: scheduleDoseReminders()

> **scheduleDoseReminders**(`doses`, `options?`): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:61](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/notificationService.ts#L61)

Schedules two local notifications per future dose: five minutes before and at dose time.

## Parameters

### doses

`object`[]

Dose instances with `id` and `scheduledTime`; past doses are skipped.

### options?

[`ScheduleDoseRemindersOptions`](../interfaces/ScheduleDoseRemindersOptions.md)

Discrete copy, silent channel, or force scheduling.

## Returns

`Promise`\<`void`\>

Resolves when scheduling completes; no-ops if notifications disabled (unless `force`), permission denied, or list empty.

## Remarks

Notification identifiers are `{doseId}-5min` and `{doseId}-ontime` for later cancellation.
