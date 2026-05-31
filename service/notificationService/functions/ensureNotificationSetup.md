# Function: ensureNotificationSetup()

> **ensureNotificationSetup**(): `Promise`\<`boolean`\>

Defined in: [service/notificationService.ts:19](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/notificationService.ts#L19)

Requests notification permissions and configures Android notification channels.

## Returns

`Promise`\<`boolean`\>

`true` if notifications are granted; `false` if denied or unavailable.

## Remarks

Creates separate channels for normal and silent dose reminders on Android.
