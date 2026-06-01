# Function: getGreeting()

> **getGreeting**(): `string`

Defined in: [const/greetings.ts:24](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/const/greetings.ts#L24)

Returns a time-appropriate greeting for the current local clock.

## Returns

`string`

One of [GREETINGS](../wiki/const.greetings.Variable.GREETINGS): before 12:00 morning, before 17:00 afternoon, before 21:00 evening, otherwise `"Hello"`.

## Example

```ts
const text = `${getGreeting()}, Alex`;
```
