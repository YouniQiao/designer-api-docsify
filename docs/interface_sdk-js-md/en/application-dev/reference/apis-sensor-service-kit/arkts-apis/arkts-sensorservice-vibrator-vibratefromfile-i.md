# VibrateFromFile

```TypeScript
interface VibrateFromFile
```

Represents a custom vibration pattern. Only some devices support HD vibration. If a device does not support this vibration type, error code 801 will be returned. When [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) or [vibrator.startVibration<sup>9+</sup>](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-2) is called, the value of [VibrateEffect<sup>9+</sup>](arkts-sensorservice-vibrator-vibrateeffect-t.md) can be **VibrateFromFile**, indicating that a custom vibration pattern is triggered. This mode is suitable for interactive feedback in complex scenarios (such as realistic effects triggered by emoji packs, or feedback for in-game actions/mechanics). This mode is suitable for interactive feedback scenarios where precise vibration effects need to be customized based on vibration configuration files. You are advised to call [vibrator.isHdHapticSupported](arkts-sensorservice-vibrator-ishdhapticsupported-f.md) to check whether the device supports HD vibration first.

**Since:** 10

<!--Device-vibrator-interface VibrateFromFile--><!--Device-vibrator-interface VibrateFromFile-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## hapticFd

```TypeScript
hapticFd: HapticFileDescriptor
```

File descriptor (FD) of the vibration configuration file. Ensure that the file is available and in the correct format. For details about the storage format of the vibration sequence, see [Vibration Effect Description](../../../device/sensor/vibrator-guidelines.md#vibration-effect-description).

**Type:** [HapticFileDescriptor](arkts-sensorservice-vibrator-hapticfiledescriptor-i.md)

**Since:** 10

<!--Device-VibrateFromFile-hapticFd: HapticFileDescriptor--><!--Device-VibrateFromFile-hapticFd: HapticFileDescriptor-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## type

```TypeScript
type: 'file'
```

The value **'file'** means vibration according to a vibration configuration file. The value is fixed and cannot be changed.

**Type:** 'file'

**Since:** 10

<!--Device-VibrateFromFile-type: 'file'--><!--Device-VibrateFromFile-type: 'file'-End-->

**System capability:** SystemCapability.Sensors.MiscDevice
