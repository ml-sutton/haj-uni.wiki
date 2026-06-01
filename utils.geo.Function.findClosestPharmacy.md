# Function: findClosestPharmacy()

> **findClosestPharmacy**(`origin`, `pharmacies`): [`PharmacyPlace`](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace) & `object` \| `null`

Defined in: [utils/geo.ts:60](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/geo.ts#L60)

Finds the pharmacy closest to an origin by straight-line distance.

## Parameters

### origin

User or map centre coordinates.

#### latitude

`number`

#### longitude

`number`

### pharmacies

[`PharmacyPlace`](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace)[]

Candidate places from the locator service.

## Returns

[`PharmacyPlace`](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace) & `object` \| `null`

Closest [PharmacyPlace](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace) with `distanceMeters` attached, or `null` if the list is empty.
