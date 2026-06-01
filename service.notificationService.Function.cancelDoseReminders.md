# Function: cancelDoseReminders()

> **cancelDoseReminders**(): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:126](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/notificationService.ts#L126)

Cancels all dose reminder notifications scheduled by this service.

## Returns

`Promise`\<`void`\>

Resolves after identifiers ending in `-5min` or `-ontime` are cancelled.
