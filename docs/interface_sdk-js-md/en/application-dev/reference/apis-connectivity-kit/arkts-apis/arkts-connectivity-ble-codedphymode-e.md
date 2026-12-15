# CodedPhyMode

```TypeScript
enum CodedPhyMode
```

Enumerates the coding modes for the physical channel whose type is **BLE_PHY_CODED**.

**Since:** 23

<!--Device-ble-enum CodedPhyMode--><!--Device-ble-enum CodedPhyMode-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## BLE_PHY_CODED_S2

```TypeScript
BLE_PHY_CODED_S2 = 1
```

Adds 1 bit of redundancy information each time 1 bit of valid data is sent. The transmission speed is fast, and the anti-interference capability is strong. This mode is suitable for medium distances (10 m to 100 m). The theoretical data rate is 500 kbit/s.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-CodedPhyMode-BLE_PHY_CODED_S2 = 1--><!--Device-CodedPhyMode-BLE_PHY_CODED_S2 = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## BLE_PHY_CODED_S8

```TypeScript
BLE_PHY_CODED_S8 = 2
```

Adds 7 bits of redundancy information each time 1 bit of valid data is sent. The transmission speed is slow, but the anti-interference capability is stronger. This mode is suitable for long distances (100 m to 300 m). The theoretical data rate is 125 kbit/s.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-CodedPhyMode-BLE_PHY_CODED_S8 = 2--><!--Device-CodedPhyMode-BLE_PHY_CODED_S8 = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
