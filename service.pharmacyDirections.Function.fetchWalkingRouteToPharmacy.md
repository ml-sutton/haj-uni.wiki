# Function: fetchWalkingRouteToPharmacy()

> **fetchWalkingRouteToPharmacy**(`from`, `to`): `Promise`\<[`PharmacyRoute`](../wiki/service.pharmacyDirections.TypeAlias.PharmacyRoute)\>

Defined in: [service/pharmacyDirections.ts:181](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/pharmacyDirections.ts#L181)

Fetches a walking route polyline from the user to a pharmacy.

## Parameters

### from

[`RouteCoordinate`](../wiki/service.pharmacyDirections.TypeAlias.RouteCoordinate)

User location.

### to

[`RouteCoordinate`](../wiki/service.pharmacyDirections.TypeAlias.RouteCoordinate)

Pharmacy location.

## Returns

`Promise`\<[`PharmacyRoute`](../wiki/service.pharmacyDirections.TypeAlias.PharmacyRoute)\>

Route with coordinates, distance, and estimated duration.

## Remarks

Prefers Google Directions when API key is configured; falls back to OSRM, then a straight-line estimate. Coordinates are sent to third-party routing services.
