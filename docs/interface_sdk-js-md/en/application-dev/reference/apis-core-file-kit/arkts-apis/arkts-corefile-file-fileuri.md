# @ohos.file.fileuri(File URI)

Provides fileUri APIS

**Since:** 15

<!--Device-unnamed-declare namespace fileUri--><!--Device-unnamed-declare namespace fileUri-End-->

**System capability:** SystemCapability.FileManagement.AppFileService

## Modules to Import

```TypeScript
import { fileUri } from '@kit.CoreFileKit';
```

## Summary

### Functions

| Name | Description |
| --- | --- |
| [getUriFromPath](arkts-corefile-fileuri-geturifrompath-f.md#geturifrompath-1) | Get the uri from the path of file in app sandbox |
| [getUriFromPathWithExtName](arkts-corefile-fileuri-geturifrompathwithextname-f.md#geturifrompathwithextname-1) | Obtains the URI of an application extension based on the input path and extension name(which specifies the name of the extension ability). When converting the path to a URI, Chinese characters and non-digit characters in the path are encoded into percentages and concatenated to the URI. The input path can be obtained from the application context, for example, **context.filesDir**. |

### Classes

| Name | Description |
| --- | --- |
| [FileUri](arkts-corefile-fileuri-fileuri-c.md) | FileUri represents the uri of the file. |
