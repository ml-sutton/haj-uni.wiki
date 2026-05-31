# Function: openMapsDirections()

> **openMapsDirections**(`latitude`, `longitude`, `label?`): `Promise`\<`void`\>

Defined in: [utils/openMapsDirections.ts:14](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/openMapsDirections.ts#L14)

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
