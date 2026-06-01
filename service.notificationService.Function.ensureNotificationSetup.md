# Function: ensureNotificationSetup()

> **ensureNotificationSetup**(): `Promise`\<`boolean`\>

Defined in: [service/notificationService.ts:19](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/notificationService.ts#L19)

Requests notification permissions and configures Android notification channels.

## Returns

`Promise`\<`boolean`\>

`true` if notifications are granted; `false` if denied or unavailable.

## Remarks

Creates separate channels for normal and silent dose reminders on Android.
