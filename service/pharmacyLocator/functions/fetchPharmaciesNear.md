# Function: fetchPharmaciesNear()

> **fetchPharmaciesNear**(`latitude`, `longitude`, `radiusMeters?`): `Promise`\<[`PharmacyPlace`](../type-aliases/PharmacyPlace.md)[]\>

Defined in: [service/pharmacyLocator.ts:188](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/service/pharmacyLocator.ts#L188)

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

`Promise`\<[`PharmacyPlace`](../type-aliases/PharmacyPlace.md)[]\>

Sorted list of nearby places; may be empty.

## Throws

When all providers fail (Overpass after Google fallback).

## Remarks

Uses Google Places when `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` is set and returns results; otherwise OpenStreetMap Overpass. Sends coordinates to third-party APIs—see privacy policy.
