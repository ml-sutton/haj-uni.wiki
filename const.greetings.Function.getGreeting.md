# Function: getGreeting()

> **getGreeting**(): `string`

Defined in: [const/greetings.ts:24](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/const/greetings.ts#L24)

Returns a time-appropriate greeting for the current local clock.

## Returns

`string`

One of [GREETINGS](../wiki/const.greetings.Variable.GREETINGS): before 12:00 morning, before 17:00 afternoon, before 21:00 evening, otherwise `"Hello"`.

## Example

```ts
const text = `${getGreeting()}, Alex`;
```
