# VirtualFileOnRead

```TypeScript
type VirtualFileOnRead = (id: string, offset: number, length: number) => Promise<Uint8Array>
```

从虚拟文件读取至多length字节，单次请求最大为5MiB。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-uniformDataStruct-type VirtualFileOnRead = (id: string, offset: long, length: int) => Promise<Uint8Array>--><!--Device-uniformDataStruct-type VirtualFileOnRead = (id: string, offset: long, length: int) => Promise<Uint8Array>-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 待读取文件的标识，非空且最多1024字节。 |
| offset | number | 是 | 本次读取在文件中的起始位置，单位为字节，从0开始计算。 |
| length | number | 是 | 本次最多需要提供的字节数，正常回调中取值为1～5242880（5MiB），且不超过文件剩余大小。返回的数据长度不得超过该值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;Uint8Array&gt; | Promise对象，成功时返回读取到的文件内容，空数组表示文件结束；读取失败时应reject，失败不会被视为正常文件结束，也不会回滚此前已成功读取的数据。 |
