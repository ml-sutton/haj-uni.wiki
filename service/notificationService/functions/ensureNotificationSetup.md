# Function: ensureNotificationSetup()

> **ensureNotificationSetup**(): `Promise`\<`boolean`\>

Defined in: [service/notificationService.ts:19](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L19)

Requests notification permissions and configures Android notification channels.

## Returns

`Promise`\<`boolean`\>

`true` if notifications are granted; `false` if denied or unavailable.

## Remarks

Creates separate channels for normal and silent dose reminders on Android.
