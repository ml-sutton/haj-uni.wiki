# Function: formatDistance()

> **formatDistance**(`meters`): `string`

Defined in: [utils/geo.ts:34](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/geo.ts#L34)

Formats a distance in metres for display (metres or kilometres).

## Parameters

### meters

`number`

Distance from [distanceMeters](distanceMeters.md) or similar.

## Returns

`string`

`"250 m"` under 1 km, otherwise `"1.2 km"` with one decimal.
