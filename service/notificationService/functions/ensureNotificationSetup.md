# Function: ensureNotificationSetup()

> **ensureNotificationSetup**(): `Promise`\<`boolean`\>

Defined in: [service/notificationService.ts:19](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/notificationService.ts#L19)

Requests notification permissions and configures Android notification channels.

## Returns

`Promise`\<`boolean`\>

`true` if notifications are granted; `false` if denied or unavailable.

## Remarks

Creates separate channels for normal and silent dose reminders on Android.
