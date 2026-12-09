# getUriFromPathWithExtName

## Modules to Import

```TypeScript
import { fileUri } from '@kit.CoreFileKit';
```

## getUriFromPathWithExtName

```TypeScript
function getUriFromPathWithExtName(path: string, extensionName: string): string
```

Obtains the URI of an application extension based on the input path and extension name(which specifies the name of the extension ability). When converting the path to a URI, Chinese characters and non-digit characters in the path are encoded into percentages and concatenated to the URI. The input path can be obtained from the application context, for example, **context.filesDir**.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-fileUri-function getUriFromPathWithExtName(path: string, extensionName: string): string--><!--Device-fileUri-function getUriFromPathWithExtName(path: string, extensionName: string): string-End-->

**System capability:** SystemCapability.FileManagement.AppFileService

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| path | string | Yes | Sandbox path of the file. Chinese characters and non-digit characters in the path are encoded into percentages. If the parameter is invalid, error code 401 is thrown. |
| extensionName | string | Yes | Extension ability name of the application. If the parameter is invalid, error code 401 is thrown. |

**Return value:**

| Type | Description |
| --- | --- |
| string | Generated URI. |
