# HapticFileDescriptor

```TypeScript
interface HapticFileDescriptor
```

Describes the FD of a custom vibration configuration file. Ensure that the file is available, and the parameters in it can be obtained from the sandbox path by calling [fileIo.open](../../../reference/apis-core-file-kit/js-apis-file-fs.md#fileioopen) or from the HAP resource by calling [getRawFd](../../apis-localization-kit/arkts-apis/arkts-localization-resourcemanager-resourcemanager-i.md#getrawfd-1). The use case is as follows: The system triggers vibration according to the sequence set in a configuration file, based on the specified offset and length. For details about the storage format of the vibration sequence, see [Vibration Effect Description](../../../device/sensor/vibrator-guidelines.md#vibration-effect-description). Pay attention to the following when using this method:

- After the vibration ends, you are advised to close the file descriptor in a timely manner to prevent resource leaks. The file descriptor obtained using **getRawFd** must be closed using **closeRawFd**, and the file descriptor obtained using **fileIo.open** must be closed using **fileIo.close**.

**Since:** 10

<!--Device-vibrator-interface HapticFileDescriptor--><!--Device-vibrator-interface HapticFileDescriptor-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## fd

```TypeScript
fd: number
```

FD of the custom vibration configuration file. It can be obtained from the sandbox path by calling [fileIo.open](../../../reference/apis-core-file-kit/js-apis-file-fs.md#fileioopen) API or from the HAP resource by calling [getRawFd](../../apis-localization-kit/arkts-apis/arkts-localization-resourcemanager-resourcemanager-i.md#getrawfd-1).

**Type:** number

**Since:** 10

<!--Device-HapticFileDescriptor-fd: int--><!--Device-HapticFileDescriptor-fd: int-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## length

```TypeScript
length?: number
```

Resource length, in bytes. The default value is the length from the offset position to the end of the file. The value cannot exceed the valid range of the file. Use scenarios: This parameter is applicable when the vibration configuration file contains multiple vibration effects and you need to specify vibration of the specific duration. If this parameter is not specified, all content from the offset position to the end of the file is read by default.

**Type:** number

**Since:** 10

<!--Device-HapticFileDescriptor-length?: long--><!--Device-HapticFileDescriptor-length?: long-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## offset

```TypeScript
offset?: number
```

Offset from the start position of the file, in bytes. The default value is **0**, indicating the start position of the file. The value cannot exceed the valid range of the file. Use scenarios: This parameter is applicable when the vibration configuration file contains multiple vibration effects and you need to specify the start position of the vibration. If this parameter is not specified, the vibration starts from the start position of the file by default.

**Type:** number

**Since:** 10

<!--Device-HapticFileDescriptor-offset?: long--><!--Device-HapticFileDescriptor-offset?: long-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
