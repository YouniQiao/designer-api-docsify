# ServerResponse

```TypeScript
interface ServerResponse
```

Defines the structure of server response to a read/write request from the client.

**Since:** 10

<!--Device-ble-interface ServerResponse--><!--Device-ble-interface ServerResponse-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## Modules to Import

```TypeScript
import { ble } from '@kit.ConnectivityKit';
```

## deviceId

```TypeScript
deviceId: string
```

Bluetooth device address of the client. Example: XX:XX:XX:XX:XX:XX

**Type:** string

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ServerResponse-deviceId: string--><!--Device-ServerResponse-deviceId: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## offset

```TypeScript
offset: number
```

Read/write offset. It must be the same as the **offset** in the read/write request sent from the client.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ServerResponse-offset: int--><!--Device-ServerResponse-offset: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## status

```TypeScript
status: number
```

Response state. Set this parameter to **0**, which indicates a normal response.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ServerResponse-status: int--><!--Device-ServerResponse-status: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## transId

```TypeScript
transId: number
```

Transaction identifier of the read/write request. It must be the same as the **transId** in the response returned by the server.

**Type:** number

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ServerResponse-transId: int--><!--Device-ServerResponse-transId: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

## value

```TypeScript
value: ArrayBuffer
```

Response data.

**Type:** ArrayBuffer

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-ServerResponse-value: ArrayBuffer--><!--Device-ServerResponse-value: ArrayBuffer-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core
