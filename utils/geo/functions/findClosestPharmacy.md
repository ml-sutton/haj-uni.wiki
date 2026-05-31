# Function: findClosestPharmacy()

> **findClosestPharmacy**(`origin`, `pharmacies`): [`PharmacyPlace`](../../../service/pharmacyLocator/type-aliases/PharmacyPlace.md) & `object` \| `null`

Defined in: [utils/geo.ts:60](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/geo.ts#L60)

Finds the pharmacy closest to an origin by straight-line distance.

## Parameters

### origin

User or map centre coordinates.

#### latitude

`number`

#### longitude

`number`

### pharmacies

[`PharmacyPlace`](../../../service/pharmacyLocator/type-aliases/PharmacyPlace.md)[]

Candidate places from the locator service.

## Returns

[`PharmacyPlace`](../../../service/pharmacyLocator/type-aliases/PharmacyPlace.md) & `object` \| `null`

Closest [PharmacyPlace](../../../service/pharmacyLocator/type-aliases/PharmacyPlace.md) with `distanceMeters` attached, or `null` if the list is empty.
