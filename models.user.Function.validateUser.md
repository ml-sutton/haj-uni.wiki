# Function: validateUser()

> **validateUser**(`data`): `object`

Defined in: [models/user.ts:33](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/models/user.ts#L33)

Parses and validates unknown input as a [User](../wiki/models.user.TypeAlias.User).

## Parameters

### data

`unknown`

Raw JSON or object from storage or backup.

## Returns

`object`

A validated [User](../wiki/models.user.TypeAlias.User).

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

When the shape does not match [userSchema](../wiki/models.user.Variable.userSchema).
