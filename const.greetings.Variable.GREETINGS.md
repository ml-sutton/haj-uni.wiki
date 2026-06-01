# Variable: GREETINGS

> `const` **GREETINGS**: readonly \[`"Good morning"`, `"Good afternoon"`, `"Good evening"`, `"Hello"`\]

Defined in: [const/greetings.ts:7](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/const/greetings.ts#L7)

Greeting strings indexed by time-of-day bucket: morning, afternoon, evening, and a generic fallback.

## Remarks

Used by [getGreeting](../wiki/const.greetings.Function.getGreeting) based on the device's local hour (0–23).
