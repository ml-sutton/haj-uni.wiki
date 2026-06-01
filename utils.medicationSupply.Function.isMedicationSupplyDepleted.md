# Function: isMedicationSupplyDepleted()

> **isMedicationSupplyDepleted**(`med`): `boolean`

Defined in: [utils/medicationSupply.ts:9](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/medicationSupply.ts#L9)

Whether the user has no remaining units of this medication on hand.

## Parameters

### med

Medication including current [Medication.quantity](../wiki/models.medication.Variable.medicationSchema).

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
