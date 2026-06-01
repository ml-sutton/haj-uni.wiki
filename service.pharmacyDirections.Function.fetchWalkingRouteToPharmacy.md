# Function: fetchWalkingRouteToPharmacy()

> **fetchWalkingRouteToPharmacy**(`from`, `to`): `Promise`\<[`PharmacyRoute`](../wiki/service.pharmacyDirections.TypeAlias.PharmacyRoute)\>

Defined in: [service/pharmacyDirections.ts:181](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/pharmacyDirections.ts#L181)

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
