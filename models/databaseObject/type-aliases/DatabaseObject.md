# Type Alias: DatabaseObject

> **DatabaseObject** = `object`

Defined in: [models/databaseObject.ts:10](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/databaseObject.ts#L10)

Combined shape of persisted database partitions: encrypted user data and plaintext preferences.

## Properties

### safePreferences

> **safePreferences**: [`SafePreferences`](../../preferences/type-aliases/SafePreferences.md)

Defined in: [models/databaseObject.ts:12](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/databaseObject.ts#L12)

Theme, privacy toggles, and other non-sensitive settings (stored in the clear).

***

### user

> **user**: [`User`](../../user/type-aliases/User.md)

Defined in: [models/databaseObject.ts:11](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/databaseObject.ts#L11)

Profile, medications, notes, and secure preferences (encrypted at rest).
