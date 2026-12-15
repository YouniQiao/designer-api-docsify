# ErrorReason

```TypeScript
enum ErrorReason
```

Enumerates error causes.

**Since:** 23

<!--Device-hid-enum ErrorReason--><!--Device-hid-enum ErrorReason-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_INVALID_PARAM

```TypeScript
RSP_INVALID_PARAM = 4
```

Invalid parameter. It is recommended that the host check whether the parameters in the request are beyond the scope declared by the local end or do not comply with the definition of the report descriptor.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_INVALID_PARAM = 4--><!--Device-ErrorReason-RSP_INVALID_PARAM = 4-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_INVALID_REPORT_ID

```TypeScript
RSP_INVALID_REPORT_ID = 2
```

Invalid report ID. It is recommended that the host confirm the supported ID list and resend the message using the correct ID.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_INVALID_REPORT_ID = 2--><!--Device-ErrorReason-RSP_INVALID_REPORT_ID = 2-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_NOT_READY

```TypeScript
RSP_NOT_READY = 1
```

The device is not ready to process the request. It is recommended that the host retry the operation later.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_NOT_READY = 1--><!--Device-ErrorReason-RSP_NOT_READY = 1-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_SUCCESS

```TypeScript
RSP_SUCCESS = 0
```

Success. No exception occurs.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_SUCCESS = 0--><!--Device-ErrorReason-RSP_SUCCESS = 0-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_UNKNOWN

```TypeScript
RSP_UNKNOWN = 14
```

Unknown error. It is recommended that the host record the error context and try again.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_UNKNOWN = 14--><!--Device-ErrorReason-RSP_UNKNOWN = 14-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## RSP_UNSUPPORTED_REQ

```TypeScript
RSP_UNSUPPORTED_REQ = 3
```

The current request is not supported. It is recommended that the host check whether the current request type or report type is supported by the local end in the current protocol mode.

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-ErrorReason-RSP_UNSUPPORTED_REQ = 3--><!--Device-ErrorReason-RSP_UNSUPPORTED_REQ = 3-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
