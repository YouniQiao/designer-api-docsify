# @ohos.file.fileuri(文件URI)

提供文件URI相关接口，可用于URI与应用沙箱路径之间的转换。

**起始版本：** 15

<!--Device-unnamed-declare namespace fileUri--><!--Device-unnamed-declare namespace fileUri-End-->

**系统能力：** SystemCapability.FileManagement.AppFileService

## 导入模块

```TypeScript
import { fileUri } from '@kit.CoreFileKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [getUriFromPath](arkts-corefile-fileuri-geturifrompath-f.md#geturifrompath-1) | 通过应用沙箱内的文件路径生成URI。路径中的中文及非数字字母的特殊字符会进行百分号编码。 |
| [getUriFromPathWithExtName](arkts-corefile-fileuri-geturifrompathwithextname-f.md#geturifrompathwithextname-1) | 通过传入的路径path和extensionName（用于指定应用扩展extensionAbility名称）生成应用扩展的URI；将path转URI时，路径中的中文及非数字字母的特殊字符将会被百分号编码，拼接在URI中。传入路径可通过应用上下文获取，例如context.filesDir。 |

### 类

| 名称 | 说明 |
| --- | --- |
| [FileUri](arkts-corefile-fileuri-fileuri-c.md) | FileUri表示文件的URI，继承自uri.URI。 |
