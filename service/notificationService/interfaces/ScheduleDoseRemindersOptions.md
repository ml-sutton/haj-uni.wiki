# Interface: ScheduleDoseRemindersOptions

Defined in: [service/notificationService.ts:44](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L44)

Options for [scheduleDoseReminders](../functions/scheduleDoseReminders.md) controlling copy and delivery behavior.

## Properties

### force?

> `optional` **force?**: `boolean`

Defined in: [service/notificationService.ts:50](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L50)

Force scheduling even when `notificationsEnabled` in safe preferences is false.

***

### isDiscrete?

> `optional` **isDiscrete?**: `boolean`

Defined in: [service/notificationService.ts:46](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L46)

When true, uses discrete notification copy (e.g. generic "shark fact" style).

***

### isSilent?

> `optional` **isSilent?**: `boolean`

Defined in: [service/notificationService.ts:48](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L48)

When true, deliver reminders silently (no notification sound).
