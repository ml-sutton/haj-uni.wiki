# Function: getGreeting()

> **getGreeting**(): `string`

Defined in: [const/greetings.ts:24](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/const/greetings.ts#L24)

Returns a time-appropriate greeting for the current local clock.

## Returns

`string`

One of [GREETINGS](../variables/GREETINGS.md): before 12:00 morning, before 17:00 afternoon, before 21:00 evening, otherwise `"Hello"`.

## Example

```ts
const text = `${getGreeting()}, Alex`;
```
