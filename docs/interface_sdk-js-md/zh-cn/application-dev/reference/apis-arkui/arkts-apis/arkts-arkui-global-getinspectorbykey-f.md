# getInspectorByKey

## 导入模块

```TypeScript
```

## getInspectorByKey

```TypeScript
export declare function getInspectorByKey(id: string): string
```

根据id获取组件的所有属性，不包括子组件信息。此接口仅用于对应用的测试，使用时建议等应用启动且布局完成后再调用此接口。由于耗时长，不建议使用。

**起始版本：** 9

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare function getInspectorByKey(id: string): string--><!--Device-unnamed-export declare function getInspectorByKey(id: string): string-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**测试接口：** 此接口仅在自动化测试脚本中使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 要获取属性的组件的id。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 组件属性列表的JSON字符串。<br>**说明：** <br>字符串信息包含组件的tag、id、位置信息（相对于窗口左上角的坐标）以及用于测试检查的组件所包含的相关属性信息。组件中每个字段的含义请参考getInspectorInfo的返回值说明。 |
