# Function: getGreeting()

> **getGreeting**(): `string`

Defined in: [const/greetings.ts:24](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/const/greetings.ts#L24)

Returns a time-appropriate greeting for the current local clock.

## Returns

`string`

One of [GREETINGS](../wiki/const.greetings.Variable.GREETINGS): before 12:00 morning, before 17:00 afternoon, before 21:00 evening, otherwise `"Hello"`.

## Example

```ts
const text = `${getGreeting()}, Alex`;
```
