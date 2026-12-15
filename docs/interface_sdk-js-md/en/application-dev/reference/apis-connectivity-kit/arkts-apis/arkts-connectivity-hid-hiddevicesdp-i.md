# HidDeviceSdp

```TypeScript
interface HidDeviceSdp
```

Describes the service registration configuration of an HID device in the service discovery protocol ([SDP](../../../connectivity/bluetooth/terminology.md#sdp)). This API defines the identity, capability description, and protocol characteristics of an HID device, which are key parameters for an HID host to discover, identify, and connect an HID device.

**Since:** 23

<!--Device-hid-interface HidDeviceSdp--><!--Device-hid-interface HidDeviceSdp-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## description

```TypeScript
description: string
```

Description of an HID device, in bytes. The value range is [1, 50].

**Type:** string

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceSdp-description: string--><!--Device-HidDeviceSdp-description: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## descriptors

```TypeScript
descriptors: Uint8Array
```

Descriptor used to define Bluetooth HID device capabilities. The descriptors will assign a unique ID to each supported report and define the length, structure, and field meanings in the report. Setting this parameter must comply with the [USB HID](https://www.usb.org/hid) specifications.

**Type:** Uint8Array

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceSdp-descriptors: Uint8Array--><!--Device-HidDeviceSdp-descriptors: Uint8Array-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## name

```TypeScript
name: string
```

Name of an HID device, in bytes. The value range is [1, 50].

**Type:** string

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceSdp-name: string--><!--Device-HidDeviceSdp-name: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## provider

```TypeScript
provider: string
```

Manufacturer information of an HID device, in bytes. The value range is [1, 50].

**Type:** string

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceSdp-provider: string--><!--Device-HidDeviceSdp-provider: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## subclass

```TypeScript
subclass: Subclass
```

Type of an HID device.

**Type:** [Subclass](arkts-connectivity-hid-subclass-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceSdp-subclass: Subclass--><!--Device-HidDeviceSdp-subclass: Subclass-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
