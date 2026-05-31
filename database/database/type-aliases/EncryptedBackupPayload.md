# Type Alias: EncryptedBackupPayload

> **EncryptedBackupPayload** = `object`

Defined in: [database/database.ts:324](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L324)

JSON shape exported for cloud backup or file export.

## Properties

### encrypted

> **encrypted**: `string`

Defined in: [database/database.ts:325](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L325)

AES ciphertext blob (`iv:base64`) or legacy plaintext JSON.

***

### safePreferences?

> `optional` **safePreferences?**: [`SafePreferences`](../../../models/preferences/type-aliases/SafePreferences.md)

Defined in: [database/database.ts:329](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L329)

Optional plaintext safe prefs included in the backup bundle.

***

### salt

> **salt**: `string`

Defined in: [database/database.ts:326](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L326)

Hex salt for PIN KDF.

***

### wrappedMasterByMnemonic?

> `optional` **wrappedMasterByMnemonic?**: `string` \| `null`

Defined in: [database/database.ts:328](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L328)

Optional mnemonic-wrapped master key.

***

### wrappedMasterByPin?

> `optional` **wrappedMasterByPin?**: `string` \| `null`

Defined in: [database/database.ts:327](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L327)

Optional PIN-wrapped master key.
