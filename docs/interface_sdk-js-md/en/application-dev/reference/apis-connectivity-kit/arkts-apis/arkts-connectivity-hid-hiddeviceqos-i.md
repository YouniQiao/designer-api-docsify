# HidDeviceQos

```TypeScript
interface HidDeviceQos
```

Describes the QoS parameters of an HID device. This API defines the traffic control, delay guarantee, and reliability policy of an HID data transmission channel, optimizing Bluetooth transmission performance and ensuring real-time responsiveness of the device.

**Since:** 23

<!--Device-hid-interface HidDeviceQos--><!--Device-hid-interface HidDeviceQos-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { hid } from '@kit.ConnectivityKit';
```

## delayVariation

```TypeScript
delayVariation?: number
```

Latency fluctuation range allowed, in μs. The default value is **-1**, indicating that there is no latency fluctuation range limit.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-delayVariation?: int--><!--Device-HidDeviceQos-delayVariation?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## latency

```TypeScript
latency?: number
```

Maximum latency allowed, in μs. The default value is **-1**, indicating that there is no latency limit.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-latency?: int--><!--Device-HidDeviceQos-latency?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## peakBandwidth

```TypeScript
peakBandwidth?: number
```

Maximum transfer rate, in bytes/s. The default value is **0**, indicating that there is no limit on the transfer rate.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-peakBandwidth?: int--><!--Device-HidDeviceQos-peakBandwidth?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## serviceType

```TypeScript
serviceType?: ServiceType
```

Service type. The default value is **SERVICE_BEST_EFFORT**.

**Type:** [ServiceType](arkts-connectivity-hid-servicetype-e.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-serviceType?: ServiceType--><!--Device-HidDeviceQos-serviceType?: ServiceType-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## tokenBucketSize

```TypeScript
tokenBucketSize?: number
```

Maximum amount of data that can exceed the value of **tokenRate** in a short period of time, in bytes. The default value is **0**, indicating that there is no limit on the maximum amount of data.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-tokenBucketSize?: int--><!--Device-HidDeviceQos-tokenBucketSize?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## tokenRate

```TypeScript
tokenRate?: number
```

Average amount of data that can be transmitted per unit time, in byte/s. The default value is **0**, indicating that there is no limit on the average amount of data.

**Type:** number

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-HidDeviceQos-tokenRate?: int--><!--Device-HidDeviceQos-tokenRate?: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
