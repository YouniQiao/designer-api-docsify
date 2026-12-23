# VirtualFileOnStat

```TypeScript
type VirtualFileOnStat = (id: string) => Promise<VirtualFileItem>
```

通过文件id返回对应虚拟文件的信息，如文件名、大小和修改时间。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-uniformDataStruct-type VirtualFileOnStat = (id: string) => Promise<VirtualFileItem>--><!--Device-uniformDataStruct-type VirtualFileOnStat = (id: string) => Promise<VirtualFileItem>-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 虚拟文件的标识。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[VirtualFileItem](arkts-arkdata-uniformdatastruct-virtualfileitem-i.md)&gt; | Promise对象，返回虚拟文件元数据，其中size必须为非负整数。 |
