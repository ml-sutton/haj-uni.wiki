# Function: cancelDoseReminders()

> **cancelDoseReminders**(): `Promise`\<`void`\>

Defined in: [service/notificationService.ts:126](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/service/notificationService.ts#L126)

Cancels all dose reminder notifications scheduled by this service.

## Returns

`Promise`\<`void`\>

Resolves after identifiers ending in `-5min` or `-ontime` are cancelled.
