# VirtualFileOnRead

```TypeScript
type VirtualFileOnRead = (id: string, offset: number, length: number) => Promise<Uint8Array>
```

Reads a maximum of length bytes from a virtual file. The maximum length of a single request is 5 MiB. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-uniformDataStruct-type VirtualFileOnRead = (id: string, offset: long, length: int) => Promise<Uint8Array>--><!--Device-uniformDataStruct-type VirtualFileOnRead = (id: string, offset: long, length: int) => Promise<Uint8Array>-End-->

**System capability:** SystemCapability.DistributedDataManager.UDMF.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| id | string | Yes | ID of the file to be read. The value cannot be empty and contains a maximum of 1024 bytes. |
| offset | number | Yes | Start position of the current read in the file. The unit is byte. The value starts from 0. |
| length | number | Yes | Maximum number of bytes that need to be provided. In normal callback, the value ranges from 1 to 5242880(5 MiB), and the value cannot exceed the remaining size of the file. The length of the returned data cannot exceed this value. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise object. If the operation is successful, the read file content is returned. An empty array indicates that the file ends. If the read fails, reject the data. The failure is not regarded as the end of the normal file, and the data that has been successfully read is not rolled back. |
