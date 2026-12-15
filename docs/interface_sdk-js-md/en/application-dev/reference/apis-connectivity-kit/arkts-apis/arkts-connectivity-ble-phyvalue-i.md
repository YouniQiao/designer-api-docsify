# PhyValue

```TypeScript
interface PhyValue
```

Enumerates the physical channel types of the link.

**Since:** 23

<!--Device-ble-interface PhyValue--><!--Device-ble-interface PhyValue-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## phyMode

```TypeScript
phyMode?: CodedPhyMode
```

Encoding mode of the physical channel whose type is [BLE_PHY_CODED](arkts-connectivity-ble-blephy-e.md).

The default value is **0**, indicating that no specific encoding mode is specified and the Bluetooth subsystem determines the encoding mode.

**Type:** [CodedPhyMode](arkts-connectivity-ble-codedphymode-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-PhyValue-phyMode?: CodedPhyMode--><!--Device-PhyValue-phyMode?: CodedPhyMode-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## rxPhy

```TypeScript
rxPhy: BlePhy
```

Type of the physical channel on the receiver.

**Type:** [BlePhy](arkts-connectivity-ble-blephy-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-PhyValue-rxPhy: BlePhy--><!--Device-PhyValue-rxPhy: BlePhy-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## txPhy

```TypeScript
txPhy: BlePhy
```

Type of the physical channel on the sender.

**Type:** [BlePhy](arkts-connectivity-ble-blephy-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-PhyValue-txPhy: BlePhy--><!--Device-PhyValue-txPhy: BlePhy-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
