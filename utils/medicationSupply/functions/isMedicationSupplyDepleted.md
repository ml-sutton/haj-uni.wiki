# Function: isMedicationSupplyDepleted()

> **isMedicationSupplyDepleted**(`med`): `boolean`

Defined in: [utils/medicationSupply.ts:9](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/medicationSupply.ts#L9)

Whether the user has no remaining units of this medication on hand.

## Parameters

### med

Medication including current [Medication.quantity](../../../models/medication/variables/medicationSchema.md).

#### dosages

`object`[] = `...`

#### id

`string` = `...`

#### ingestionMethod

`"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"` = `ingestionMethodSchema`

#### medicationType

`"Hormone"` \| `"Blocker"` \| `"Helper"` = `medicationTypeSchema`

#### name

`string` = `...`

#### quantity

`number` = `...`

#### refillAlertOn

`boolean` = `...`

#### refillAlertQty

`number` = `...`

## Returns

`boolean`

`true` when `quantity <= 0`.
