# Function: openMapsDirections()

> **openMapsDirections**(`latitude`, `longitude`, `label?`): `Promise`\<`void`\>

Defined in: [utils/openMapsDirections.ts:14](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/openMapsDirections.ts#L14)

Opens the system maps app with turn-by-turn walking directions to a destination.

## Parameters

### latitude

`number`

Destination latitude (WGS84).

### longitude

`number`

Destination longitude (WGS84).

### label?

`string`

Optional place name (used on web fallback URLs when provided).

## Returns

`Promise`\<`void`\>

## Remarks

Uses `maps://` on iOS, `google.navigation:` on Android, and Google Maps web on other platforms.
If the native URL cannot be opened, falls back to a Google Maps walking directions web link.
