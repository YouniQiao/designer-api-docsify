# AdvertisingState

```TypeScript
enum AdvertisingState
```

Enumerates BLE advertising states.

**Since:** 11

<!--Device-ble-enum AdvertisingState--><!--Device-ble-enum AdvertisingState-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## DISABLED

```TypeScript
DISABLED = 3
```

After [disableAdvertising](arkts-connectivity-ble-disableadvertising-f.md) is called, advertising is disabled successfully.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingState-DISABLED = 3--><!--Device-AdvertisingState-DISABLED = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## ENABLED

```TypeScript
ENABLED = 2
```

After [enableAdvertising](arkts-connectivity-ble-enableadvertising-f.md) is called, advertising is enabled successfully.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingState-ENABLED = 2--><!--Device-AdvertisingState-ENABLED = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## STARTED

```TypeScript
STARTED = 1
```

After [startAdvertising](arkts-connectivity-ble-startadvertising-f.md) is called, advertising is successfully started and related resources are allocated.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingState-STARTED = 1--><!--Device-AdvertisingState-STARTED = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## STOPPED

```TypeScript
STOPPED = 4
```

After [stopAdvertising](arkts-connectivity-ble-stopadvertising-f.md) is called, advertising is disabled successfully and the resources allocated during initial advertising are released.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-AdvertisingState-STOPPED = 4--><!--Device-AdvertisingState-STOPPED = 4-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
