# Function: cancelDoseReminders()

> **cancelDoseReminders**(): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:126](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/notificationService.ts#L126)

Cancels all dose reminder notifications scheduled by this service.

## Returns

`Promise`\<`void`\>

Resolves after identifiers ending in `-5min` or `-ontime` are cancelled.
