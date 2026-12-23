# VirtualFileOnCancel

```TypeScript
type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>
```

根据文件标识列表取消对应文件的待处理任务。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-uniformDataStruct-type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>--><!--Device-uniformDataStruct-type VirtualFileOnCancel = (idList: Array<string>) => Promise<void>-End-->

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| idList | Array&lt;string&gt; | 是 | 需要取消待处理任务的虚拟文件标识列表，可能包含重复id。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。应用完成取消处理时resolve，处理失败时reject；该结果不改变UDMF的会话清理或读取失败处理。 |
