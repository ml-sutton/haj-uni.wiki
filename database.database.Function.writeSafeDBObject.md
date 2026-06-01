# Function: writeSafeDBObject()

> **writeSafeDBObject**(`object`): `Promise`\<`void`\>

Defined in: [database/database.ts:487](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/database/database.ts#L487)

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
