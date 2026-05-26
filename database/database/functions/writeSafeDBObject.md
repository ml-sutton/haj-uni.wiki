# Function: writeSafeDBObject()

> **writeSafeDBObject**(`object`): `Promise`\<`void`\>

Defined in: [database/database.ts:487](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/database/database.ts#L487)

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
