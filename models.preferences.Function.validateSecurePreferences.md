# Function: validateSecurePreferences()

> **validateSecurePreferences**(`data`): `object`

Defined in: [models/preferences.ts:69](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/models/preferences.ts#L69)

Parses and validates unknown input as [SecurePreferences](../wiki/models.preferences.TypeAlias.SecurePreferences).

## Parameters

### data

`unknown`

Raw preferences object (typically nested under user data).

## Returns

Validated [SecurePreferences](../wiki/models.preferences.TypeAlias.SecurePreferences).

### dosesPerDosage

> **dosesPerDosage**: `number`

Number of doses to create when creating a new dosage. Long-press save = 1 one-off dose.

### lastRecoveryVerifiedAt

> **lastRecoveryVerifiedAt**: `Date` \| `null`

### selfDestructAfterFailedAttempts

> **selfDestructAfterFailedAttempts**: `number`

## Throws

When validation fails.
