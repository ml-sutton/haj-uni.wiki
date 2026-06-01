# Type Alias: DatabaseObject

> **DatabaseObject** = `object`

Defined in: [models/databaseObject.ts:10](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/databaseObject.ts#L10)

Combined shape of persisted database partitions: encrypted user data and plaintext preferences.

## Properties

### safePreferences

> **safePreferences**: [`SafePreferences`](../wiki/models.preferences.TypeAlias.SafePreferences)

Defined in: [models/databaseObject.ts:12](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/databaseObject.ts#L12)

Theme, privacy toggles, and other non-sensitive settings (stored in the clear).

***

### user

> **user**: [`User`](../wiki/models.user.TypeAlias.User)

Defined in: [models/databaseObject.ts:11](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/databaseObject.ts#L11)

Profile, medications, notes, and secure preferences (encrypted at rest).
