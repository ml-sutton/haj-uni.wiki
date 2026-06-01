# Function: cancelDoseReminders()

> **cancelDoseReminders**(): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:126](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/notificationService.ts#L126)

Cancels all dose reminder notifications scheduled by this service.

## Returns

`Promise`\<`void`\>

Resolves after identifiers ending in `-5min` or `-ontime` are cancelled.
