# Function: validateUser()

> **validateUser**(`data`): `object`

Defined in: [models/user.ts:33](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/user.ts#L33)

Parses and validates unknown input as a [User](../type-aliases/User.md).

## Parameters

### data

`unknown`

Raw JSON or object from storage or backup.

## Returns

`object`

A validated [User](../type-aliases/User.md).

### medications

> **medications**: `object`[]

### notes

> **notes**: `object`[]

### preferences

> **preferences**: `object` = `securePreferencesSchema`

#### preferences.dosesPerDosage

> **dosesPerDosage**: `number`

Number of doses to create when creating a new dosage. Long-press save = 1 one-off dose.

#### preferences.lastRecoveryVerifiedAt

> **lastRecoveryVerifiedAt**: `Date` \| `null`

#### preferences.selfDestructAfterFailedAttempts

> **selfDestructAfterFailedAttempts**: `number`

### pronouns

> **pronouns**: `string`[]

### username

> **username**: `string`

## Throws

When the shape does not match [userSchema](../variables/userSchema.md).
