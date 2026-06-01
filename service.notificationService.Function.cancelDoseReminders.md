# Function: cancelDoseReminders()

> **cancelDoseReminders**(): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:126](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/notificationService.ts#L126)

Cancels all dose reminder notifications scheduled by this service.

## Returns

`Promise`\<`void`\>

Resolves after identifiers ending in `-5min` or `-ontime` are cancelled.
