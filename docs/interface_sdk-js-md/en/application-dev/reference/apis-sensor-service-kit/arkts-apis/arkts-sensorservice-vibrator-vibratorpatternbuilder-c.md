# VibratorPatternBuilder

```TypeScript
class VibratorPatternBuilder
```

Provides methods for adding continuous and transient vibration events and generating a **VibratorPattern** object. Use process: Call [addContinuousEvent](#addcontinuousevent) or [addTransientEvent](#addtransientevent) to add vibration events, call [build](#build) to generate a **VibratorPattern** object, and then pass the object as the **pattern parameter** of [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md) to [vibrator.startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) to trigger vibration. This API is used when you need to flexibly combine vibration events (long vibration and short vibration) to create a custom vibration pattern. This API is applicable to interactive feedback scenarios that require dynamic arrangement of vibration events (such as realistic effects of emoji packs, or feedback for in-game actions). Compared with **VibrateFromFile**, which transfers vibration events using file descriptors, **VibratorPatternBuilder** transfers vibration events using vibration event arrays, supporting more flexible arrangement and combination of vibration events.

**Since:** 18

<!--Device-vibrator-class VibratorPatternBuilder--><!--Device-vibrator-class VibratorPatternBuilder-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

## Modules to Import

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
```

## addContinuousEvent

```TypeScript
addContinuousEvent(time: number, duration: number, options?: ContinuousParam): VibratorPatternBuilder
```

Adds a long vibration event. After adding the event, use the build (#build18) method to generate a **VibratorPattern** (**#vibratorpattern18**) object. Adds a continuous vibration event to a custom vibration pattern. This method is applicable to scenarios where continuous vibration feedback is required, such as engine vibration and haptic vibration. This API returns a **VibratorPatternBuilder** object, which allows you to call **addContinuousEvent** or **addTransientEvent** to add more vibration events.

**Since:** 18

<!--Device-VibratorPatternBuilder-addContinuousEvent(time: int, duration: int, options?: ContinuousParam): VibratorPatternBuilder--><!--Device-VibratorPatternBuilder-addContinuousEvent(time: int, duration: int, options?: ContinuousParam): VibratorPatternBuilder-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| time | number | Yes | Start time of the long vibration event, in ms. The value must be an integer within the range of (0,1800000]. Use scenarios: Specify the start time of a long vibration event in the vibration sequence. The time values of multiple events cannot overlap. |
| duration | number | Yes | Duration of the long vibration event, in ms. The value must be an integer within the range of (0,5000]. |
| options | [ContinuousParam](arkts-sensorservice-vibrator-continuousparam-i.md) | No | Optional parameters used to specify the vibration intensity, frequency, vibration adjustment curve, and channel ID of a long vibration event. If this parameter is left empty, the default values of the parameters are used (**100** for **intensity**, **50** for **frequency**, and **0** for **index**). |

**Return value:**

| Type | Description |
| --- | --- |
| [VibratorPatternBuilder](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md) | **VibratorPatternBuilder** object representing a long vibration event. You can continue to chain call **addContinuousEvent** or **addTransientEvent** to add more vibration events, and then call [build](#build) to generate a **VibratorPattern** object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

let builder = new vibrator.VibratorPatternBuilder();
// Use try catch to capture possible exceptions.
try {
  let pointsMe: vibrator.VibratorCurvePoint[] = [
    { time: 0, intensity: 0, frequency: -7 },
    { time: 42, intensity: 1, frequency: -6 },
    { time: 128, intensity: 0.94, frequency: -4 },
    { time: 217, intensity: 0.63, frequency: -14 },
    { time: 763, intensity: 0.48, frequency: -14 },
    { time: 1125, intensity: 0.53, frequency: -10 },
    { time: 1503, intensity: 0.42, frequency: -14 },
    { time: 1858, intensity: 0.39, frequency: -14 },
    { time: 2295, intensity: 0.34, frequency: -17 },
    { time: 2448, intensity: 0.21, frequency: -14 },
    { time: 2468, intensity: 0, frequency: -21 }
  ] // No less than four VibratorCurvePoint objects must be set. The maximum value is 16.
  let param: vibrator.ContinuousParam = {
    intensity: 97,
    frequency: 34,
    points:pointsMe,
    index: 0
  }
  builder.addContinuousEvent(0, 2468, param);
  console.info(`addContinuousEvent builder is ${builder.build()}`);
} catch(error) {
  let e: BusinessError = error as BusinessError;
  console.error(`Exception. Code ${e.code}`);
}
```

## addTransientEvent

```TypeScript
addTransientEvent(time: number, options?: TransientParam): VibratorPatternBuilder
```

Adds a transient vibration event. After the event is added, use the [build](#build) method to generate a [VibratorPattern](arkts-sensorservice-vibrator-vibratorpattern-i.md) object. This method is applicable to scenarios where short vibration feedback is required, such as clicks and key presses. It returns a **VibratorPatternBuilder** object, which supports chain calls to add more vibration events.

**Since:** 18

<!--Device-VibratorPatternBuilder-addTransientEvent(time: int, options?: TransientParam): VibratorPatternBuilder--><!--Device-VibratorPatternBuilder-addTransientEvent(time: int, options?: TransientParam): VibratorPatternBuilder-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| time | number | Yes | Start time of the short vibration event, in ms. The value must be an integer within the range of (0,1800000]. Use scenarios: Specify the start time of a short vibration event in the vibration sequence. The time values of multiple events cannot overlap. |
| options | [TransientParam](arkts-sensorservice-vibrator-transientparam-i.md) | No | Optional parameters used to specify the vibration intensity, frequency, and channel ID of a short vibration event. If this parameter is left empty, the default values of the parameters are used (**100** for **intensity**, **50** for **frequency**, and **0** for **index**). |

**Return value:**

| Type | Description |
| --- | --- |
| [VibratorPatternBuilder](arkts-sensorservice-vibrator-vibratorpatternbuilder-c.md) | **VibratorPatternBuilder** object representing a short vibration event. You can continue to chain call **addContinuousEvent** or **addTransientEvent** to add more vibration events, and then call [build](#build) to generate a **VibratorPattern** object. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; <br> 2. Incorrect parameter types; 3. Parameter verification failed. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

let builder = new vibrator.VibratorPatternBuilder();
// Use try catch to capture possible exceptions.
try {
  let param: vibrator.TransientParam = {
    intensity: 80,
    frequency: 70,
    index: 0
  }
  builder.addTransientEvent(0, param);
  console.info(`addTransientEvent builder is ${builder.build()}`);
} catch(error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```

## build

```TypeScript
build(): VibratorPattern
```

Constructor used to create a **VibratorPattern** object, which determines the vibration sequence of short or long events. This method is applicable to scenarios where custom vibration events need to be combined into a vibration sequence and then vibration is triggered by calling [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md). You need to add vibration events by calling [addContinuousEvent](#addcontinuousevent) or [addTransientEvent](#addtransientevent) before calling this method to generate a **VibratorPattern** object. A **VibratorPattern** object is returned, which contains the start time of the vibration sequence and the array of vibration events. This object can be passed as the **pattern** parameter of **VibrateFromPattern** and passed to [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) to trigger vibration. You need to add at least one vibration event by calling [addContinuousEvent](#addcontinuousevent) or [addTransientEvent](#addtransientevent) before calling this method. Otherwise, the generated **VibratorPattern** object is an empty sequence.

**Since:** 18

<!--Device-VibratorPatternBuilder-build(): VibratorPattern--><!--Device-VibratorPatternBuilder-build(): VibratorPattern-End-->

**System capability:** SystemCapability.Sensors.MiscDevice

**Return value:**

| Type | Description |
| --- | --- |
| [VibratorPattern](arkts-sensorservice-vibrator-vibratorpattern-i.md) | Vibration pattern object. It contains the start time of the vibration pattern and the vibration event array. It can be passed as the **pattern** parameter of [VibrateFromPattern](arkts-sensorservice-vibrator-vibratefrompattern-i.md) to [startVibration](arkts-sensorservice-vibrator-startvibration-f.md#startvibration-1) to trigger vibration. |

**Examples**

```TypeScript
import { vibrator } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

let builder = new vibrator.VibratorPatternBuilder();
try {
  let param: vibrator.TransientParam = {
    intensity: 80,
    frequency: 70,
    index: 0
  }
  builder.addTransientEvent(0, param);
  console.info(`addTransientEvent builder is ${builder.build()}`);
} catch(error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
try {
  vibrator.startVibration({
    type: "pattern",
    pattern: builder.build()
  }, {
  usage: "alarm", // The switch control is subject to the selected type.
  }, (error) => {
  if (error) {
    let e: BusinessError = error as BusinessError;
    console.error(`Vibrate fail. Code: ${e.code}, message: ${e.message}`);
  } else {
    console.info(`vibrate success`);
  }
  });
} catch(error) {
  let e: BusinessError = error as BusinessError;
  console.error(`An unexpected error occurred. Code: ${e.code}, message: ${e.message}`);
}
```
