# Function: isMedicationSupplyDepleted()

> **isMedicationSupplyDepleted**(`med`): `boolean`

Defined in: [utils/medicationSupply.ts:9](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/medicationSupply.ts#L9)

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
