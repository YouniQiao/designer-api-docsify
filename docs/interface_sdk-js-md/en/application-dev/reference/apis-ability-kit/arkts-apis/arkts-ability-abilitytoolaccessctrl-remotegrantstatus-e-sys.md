# RemoteGrantStatus (System API)

```TypeScript
enum RemoteGrantStatus
```

Indicates the enumeration of the remote authorization status.

**Since:** 26.0.1

<!--Device-abilityToolAccessCtrl-enum RemoteGrantStatus--><!--Device-abilityToolAccessCtrl-enum RemoteGrantStatus-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## DISABLE

```TypeScript
DISABLE = 0x02
```

Remote authorization is disabled. Remote authorization is not allowed.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteGrantStatus-DISABLE = 0x02--><!--Device-RemoteGrantStatus-DISABLE = 0x02-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## ENABLE

```TypeScript
ENABLE = 0x01
```

Enable remote authorization to allow the device to grant permissions to the remote device.

**Since:** 26.0.1

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-RemoteGrantStatus-ENABLE = 0x01--><!--Device-RemoteGrantStatus-ENABLE = 0x01-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
