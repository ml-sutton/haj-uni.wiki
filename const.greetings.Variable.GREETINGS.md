# Variable: GREETINGS

> `const` **GREETINGS**: readonly \[`"Good morning"`, `"Good afternoon"`, `"Good evening"`, `"Hello"`\]

Defined in: [const/greetings.ts:7](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/const/greetings.ts#L7)

Greeting strings indexed by time-of-day bucket: morning, afternoon, evening, and a generic fallback.

## Remarks

Used by [getGreeting](../wiki/const.greetings.Function.getGreeting) based on the device's local hour (0–23).
