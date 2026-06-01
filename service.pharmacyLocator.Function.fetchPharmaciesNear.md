# Function: fetchPharmaciesNear()

> **fetchPharmaciesNear**(`latitude`, `longitude`, `radiusMeters?`): `Promise`\<[`PharmacyPlace`](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace)[]\>

Defined in: [service/pharmacyLocator.ts:188](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/pharmacyLocator.ts#L188)

Fetches pharmacies within a radius of a geographic point.

## Parameters

### latitude

`number`

Center latitude (degrees).

### longitude

`number`

Center longitude (degrees).

### radiusMeters?

`number` = `RADIUS_METERS`

Search radius; defaults to 2000 m when omitted.

## Returns

`Promise`\<[`PharmacyPlace`](../wiki/service.pharmacyLocator.TypeAlias.PharmacyPlace)[]\>

Sorted list of nearby places; may be empty.

## Throws

When all providers fail (Overpass after Google fallback).

## Remarks

Uses Google Places when `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` is set and returns results; otherwise OpenStreetMap Overpass. Sends coordinates to third-party APIs—see privacy policy.
