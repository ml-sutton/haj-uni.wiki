# Function: fetchWalkingRouteToPharmacy()

> **fetchWalkingRouteToPharmacy**(`from`, `to`): `Promise`\<[`PharmacyRoute`](../type-aliases/PharmacyRoute.md)\>

Defined in: [service/pharmacyDirections.ts:181](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/pharmacyDirections.ts#L181)

Fetches a walking route polyline from the user to a pharmacy.

## Parameters

### from

[`RouteCoordinate`](../type-aliases/RouteCoordinate.md)

User location.

### to

[`RouteCoordinate`](../type-aliases/RouteCoordinate.md)

Pharmacy location.

## Returns

`Promise`\<[`PharmacyRoute`](../type-aliases/PharmacyRoute.md)\>

Route with coordinates, distance, and estimated duration.

## Remarks

Prefers Google Directions when API key is configured; falls back to OSRM, then a straight-line estimate. Coordinates are sent to third-party routing services.
