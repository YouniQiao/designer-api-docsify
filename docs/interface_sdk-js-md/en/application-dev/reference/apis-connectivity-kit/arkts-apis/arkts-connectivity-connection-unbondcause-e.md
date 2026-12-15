# UnbondCause

```TypeScript
enum UnbondCause
```

Enumerates the causes of pairing failure.

**Since:** 12

<!--Device-connection-enum UnbondCause--><!--Device-connection-enum UnbondCause-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## AUTH_FAILURE

```TypeScript
AUTH_FAILURE = 2
```

Authentication failed. For example, the keys of the two devices do not match.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-UnbondCause-AUTH_FAILURE = 2--><!--Device-UnbondCause-AUTH_FAILURE = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## AUTH_REJECTED

```TypeScript
AUTH_REJECTED = 3
```

Authentication was rejected. For example, the peer device rejected the pairing request.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-UnbondCause-AUTH_REJECTED = 3--><!--Device-UnbondCause-AUTH_REJECTED = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## INTERNAL_ERROR

```TypeScript
INTERNAL_ERROR = 4
```

An internal error occurred. For example, the device does not support pairing, or the pairing process timed out.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-UnbondCause-INTERNAL_ERROR = 4--><!--Device-UnbondCause-INTERNAL_ERROR = 4-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## REMOTE_DEVICE_DOWN

```TypeScript
REMOTE_DEVICE_DOWN = 1
```

The peer device is offline. For example, Bluetooth is disabled on the peer device.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-UnbondCause-REMOTE_DEVICE_DOWN = 1--><!--Device-UnbondCause-REMOTE_DEVICE_DOWN = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## USER_REMOVED

```TypeScript
USER_REMOVED = 0
```

The user removed the device. If the pairing state [BondState](arkts-connectivity-connection-bondstate-e.md) is bonded, it also indicates that pairing is successful.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

<!--Device-UnbondCause-USER_REMOVED = 0--><!--Device-UnbondCause-USER_REMOVED = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
