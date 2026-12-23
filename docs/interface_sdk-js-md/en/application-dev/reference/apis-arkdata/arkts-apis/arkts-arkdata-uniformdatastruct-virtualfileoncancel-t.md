# VirtualFileOnCancel

```TypeScript
type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>
```

Cancel the to-be-processed task of the corresponding file based on the file ID list.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-uniformDataStruct-type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>--><!--Device-uniformDataStruct-type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| idList | Array&lt;string&gt; | Yes | ID list of virtual files whose tasks need to be canceled. Duplicate IDs may be contained. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. Resolve the application when the cancellation processing is complete; reject the application when the processing fails. This result does not change the session cleanup or read failure handling of the UDMF. |
