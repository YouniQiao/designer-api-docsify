# AccessedDLPFileInfo

```TypeScript
export interface AccessedDLPFileInfo
```

Represents the information about a DLP file opened.

**Since:** 10

<!--Device-dlpPermission-export interface AccessedDLPFileInfo--><!--Device-dlpPermission-export interface AccessedDLPFileInfo-End-->

**System capability:** SystemCapability.Security.DataLossPrevention

## Modules to Import

```TypeScript
import { dlpPermission } from '@kit.DataProtectionKit';
```

## lastOpenTime

```TypeScript
lastOpenTime: number
```

Time when the file was last opened. Unit: s.

**Type:** number

**Since:** 10

<!--Device-AccessedDLPFileInfo-lastOpenTime: number--><!--Device-AccessedDLPFileInfo-lastOpenTime: number-End-->

**System capability:** SystemCapability.Security.DataLossPrevention

## uri

```TypeScript
uri: string
```

URI of the DLP file. The value contains a maximum of 4095 bytes.

**Type:** string

**Since:** 10

<!--Device-AccessedDLPFileInfo-uri: string--><!--Device-AccessedDLPFileInfo-uri: string-End-->

**System capability:** SystemCapability.Security.DataLossPrevention
