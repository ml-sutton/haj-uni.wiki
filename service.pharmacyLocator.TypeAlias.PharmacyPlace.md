# Type Alias: PharmacyPlace

> **PharmacyPlace** = `object`

Defined in: [service/pharmacyLocator.ts:4](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/pharmacyLocator.ts#L4)

A pharmacy or chemist near the user's location for map display.

## Properties

### id

> **id**: `string`

Defined in: [service/pharmacyLocator.ts:6](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/pharmacyLocator.ts#L6)

Stable id (`place_id` from Google or `type/id` from OpenStreetMap).

***

### latitude

> **latitude**: `number`

Defined in: [service/pharmacyLocator.ts:9](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/pharmacyLocator.ts#L9)

***

### longitude

> **longitude**: `number`

Defined in: [service/pharmacyLocator.ts:10](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/pharmacyLocator.ts#L10)

***

### name

> **name**: `string`

Defined in: [service/pharmacyLocator.ts:8](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/pharmacyLocator.ts#L8)

Display name; may be generic `"Pharmacy"` when OSM has no name tag.
