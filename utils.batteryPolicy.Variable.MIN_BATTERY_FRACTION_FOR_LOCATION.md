# Variable: MIN\_BATTERY\_FRACTION\_FOR\_LOCATION

> `const` **MIN\_BATTERY\_FRACTION\_FOR\_LOCATION**: `0.3` = `0.3`

Defined in: [utils/batteryPolicy.ts:9](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/batteryPolicy.ts#L9)

Minimum battery fraction (0–1) required before the pharmacy map may use device location.

## Remarks

Reduces location use on critically low battery; see [isBatteryTooLowForLocation](../wiki/utils.batteryPolicy.Function.isBatteryTooLowForLocation).
