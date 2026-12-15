# FileHolder (System API)

```TypeScript
interface FileHolder
```

Describes the information about the file to be sent.

**Since:** 16

<!--Device-opp-interface FileHolder--><!--Device-opp-interface FileHolder-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { opp } from '@kit.ConnectivityKit';
```

## fileFd

```TypeScript
fileFd: number
```

Opened file descriptor of the file to be sent. The file descriptor must be kept open until the file transfer is complete.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-FileHolder-fileFd: int--><!--Device-FileHolder-fileFd: int-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## filePath

```TypeScript
filePath: string
```

URI of the file to be sent, for example, **file://media/Photo/1/IMG_1739266559_000/test.jpg**.

**Type:** string

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-FileHolder-filePath: string--><!--Device-FileHolder-filePath: string-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.

## fileSize

```TypeScript
fileSize: number
```

Size of the file to be sent, in bytes.

**Type:** number

**Since:** 16

**Model restriction:** This API can be used only in the stage model.

<!--Device-FileHolder-fileSize: long--><!--Device-FileHolder-fileSize: long-End-->

**System capability:** SystemCapability.Communication.Bluetooth.Core

**System API:** This is a system API.
