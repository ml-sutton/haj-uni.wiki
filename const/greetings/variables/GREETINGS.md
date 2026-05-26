# Variable: GREETINGS

> `const` **GREETINGS**: readonly \[`"Good morning"`, `"Good afternoon"`, `"Good evening"`, `"Hello"`\]

Defined in: [const/greetings.ts:7](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/const/greetings.ts#L7)

Greeting strings indexed by time-of-day bucket: morning, afternoon, evening, and a generic fallback.

## Remarks

Used by [getGreeting](../functions/getGreeting.md) based on the device's local hour (0–23).
