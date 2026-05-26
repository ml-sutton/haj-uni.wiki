# Function: validateSecurePreferences()

> **validateSecurePreferences**(`data`): `object`

Defined in: [models/preferences.ts:69](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/preferences.ts#L69)

Parses and validates unknown input as [SecurePreferences](../type-aliases/SecurePreferences.md).

## Parameters

### data

`unknown`

Raw preferences object (typically nested under user data).

## Returns

Validated [SecurePreferences](../type-aliases/SecurePreferences.md).

### dosesPerDosage

> **dosesPerDosage**: `number`

Number of doses to create when creating a new dosage. Long-press save = 1 one-off dose.

### lastRecoveryVerifiedAt

> **lastRecoveryVerifiedAt**: `Date` \| `null`

### selfDestructAfterFailedAttempts

> **selfDestructAfterFailedAttempts**: `number`

## Throws

When validation fails.
