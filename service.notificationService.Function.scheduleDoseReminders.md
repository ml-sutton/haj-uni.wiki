# Function: scheduleDoseReminders()

> **scheduleDoseReminders**(`doses`, `options?`): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:61](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L61)

Schedules two local notifications per future dose: five minutes before and at dose time.

## Parameters

### doses

`object`[]

Dose instances with `id` and `scheduledTime`; past doses are skipped.

### options?

[`ScheduleDoseRemindersOptions`](../wiki/service.notificationService.Interface.ScheduleDoseRemindersOptions)

Discrete copy, silent channel, or force scheduling.

## Returns

`Promise`\<`void`\>

Resolves when scheduling completes; no-ops if notifications disabled (unless `force`), permission denied, or list empty.

## Remarks

Notification identifiers are `{doseId}-5min` and `{doseId}-ontime` for later cancellation.
