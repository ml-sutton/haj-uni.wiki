# Function: ensureNotificationSetup()

> **ensureNotificationSetup**(): `Promise`\<`boolean`\>

Defined in: [service/notificationService.ts:19](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/notificationService.ts#L19)

Requests notification permissions and configures Android notification channels.

## Returns

`Promise`\<`boolean`\>

`true` if notifications are granted; `false` if denied or unavailable.

## Remarks

Creates separate channels for normal and silent dose reminders on Android.
