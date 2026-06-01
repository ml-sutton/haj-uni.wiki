# Function: formatDistance()

> **formatDistance**(`meters`): `string`

Defined in: [utils/geo.ts:34](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/geo.ts#L34)

Formats a distance in metres for display (metres or kilometres).

## Parameters

### meters

`number`

Distance from [distanceMeters](../wiki/utils.geo.Function.distanceMeters) or similar.

## Returns

`string`

`"250 m"` under 1 km, otherwise `"1.2 km"` with one decimal.
