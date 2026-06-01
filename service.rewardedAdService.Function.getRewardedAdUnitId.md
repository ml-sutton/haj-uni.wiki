# Function: getRewardedAdUnitId()

> **getRewardedAdUnitId**(`options?`): `string`

Defined in: [service/rewardedAdService.ts:40](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/rewardedAdService.ts#L40)

Resolves the rewarded ad unit id from environment configuration.

Falls back to Google's platform-specific rewarded test unit when unset or
when a known banner test id was configured by mistake.

## Parameters

### options?

[`RewardedAdUnitIdOptions`](../wiki/service.rewardedAdService.TypeAlias.RewardedAdUnitIdOptions) = `{}`

## Returns

`string`
