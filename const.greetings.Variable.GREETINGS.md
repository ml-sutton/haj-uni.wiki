# Variable: GREETINGS

> `const` **GREETINGS**: readonly \[`"Good morning"`, `"Good afternoon"`, `"Good evening"`, `"Hello"`\]

Defined in: [const/greetings.ts:7](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/const/greetings.ts#L7)

Greeting strings indexed by time-of-day bucket: morning, afternoon, evening, and a generic fallback.

## Remarks

Used by [getGreeting](../wiki/const.greetings.Function.getGreeting) based on the device's local hour (0–23).
