# Variable: MIN\_BATTERY\_FRACTION\_FOR\_LOCATION

> `const` **MIN\_BATTERY\_FRACTION\_FOR\_LOCATION**: `0.3` = `0.3`

Defined in: [utils/batteryPolicy.ts:9](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/batteryPolicy.ts#L9)

Minimum battery fraction (0–1) required before the pharmacy map may use device location.

## Remarks

Reduces location use on critically low battery; see [isBatteryTooLowForLocation](../wiki/utils.batteryPolicy.Function.isBatteryTooLowForLocation).
