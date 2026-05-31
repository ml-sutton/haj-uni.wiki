# Function: writeSafeDBObject()

> **writeSafeDBObject**(`object`): `Promise`\<`void`\>

Defined in: [database/database.ts:487](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L487)

Serializes and stores plaintext safe preferences.

## Parameters

### object

Preferences to persist (validated before write).

#### biometricEnabled

`boolean` = `...`

#### discreteMode

`boolean` = `...`

#### notificationsEnabled

`boolean` = `...`

#### quickExitEnabled

`boolean` = `...`

#### selfDestructEnabled

`boolean` = `...`

#### silentMode

`boolean` = `...`

#### theme

`"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"` = `...`

## Returns

`Promise`\<`void`\>
