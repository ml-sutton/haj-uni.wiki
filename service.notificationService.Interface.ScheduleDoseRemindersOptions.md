# Interface: ScheduleDoseRemindersOptions

Defined in: [service/notificationService.ts:44](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L44)

Options for [scheduleDoseReminders](../wiki/service.notificationService.Function.scheduleDoseReminders) controlling copy and delivery behavior.

## Properties

### force?

> `optional` **force?**: `boolean`

Defined in: [service/notificationService.ts:50](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L50)

Force scheduling even when `notificationsEnabled` in safe preferences is false.

***

### isDiscrete?

> `optional` **isDiscrete?**: `boolean`

Defined in: [service/notificationService.ts:46](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L46)

When true, uses discrete notification copy (e.g. generic "shark fact" style).

***

### isSilent?

> `optional` **isSilent?**: `boolean`

Defined in: [service/notificationService.ts:48](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L48)

When true, deliver reminders silently (no notification sound).
