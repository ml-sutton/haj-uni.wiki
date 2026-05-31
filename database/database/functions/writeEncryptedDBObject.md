# Function: writeEncryptedDBObject()

> **writeEncryptedDBObject**(`object`, `key`): `Promise`\<`void`\>

Defined in: [database/database.ts:499](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L499)

Validates, encrypts, and stores the user profile.

## Parameters

### object

User data to persist.

#### medications

`object`[] = `...`

#### notes

`object`[] = `...`

#### preferences

\{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \} = `securePreferencesSchema`

#### preferences.dosesPerDosage

`number` = `...`

Number of doses to create when creating a new dosage. Long-press save = 1 one-off dose.

#### preferences.lastRecoveryVerifiedAt

`Date` \| `null` = `...`

#### preferences.selfDestructAfterFailedAttempts

`number` = `...`

#### pronouns

`string`[] = `...`

#### username

`string` = `...`

### key

`string`

64-char hex AES key (master or legacy derived).

## Returns

`Promise`\<`void`\>
