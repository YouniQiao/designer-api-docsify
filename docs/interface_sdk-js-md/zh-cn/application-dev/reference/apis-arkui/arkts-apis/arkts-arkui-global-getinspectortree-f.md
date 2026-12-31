# getInspectorTree

## 导入模块

```TypeScript
```

## getInspectorTree

```TypeScript
export declare function getInspectorTree(): Object
```

获取组件树及组件属性。此接口仅用于对应用的测试，使用时建议等应用启动且布局完成后再调用此接口。由于耗时长，不建议使用。

**起始版本：** 9

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-unnamed-export declare function getInspectorTree(): Object--><!--Device-unnamed-export declare function getInspectorTree(): Object-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**测试接口：** 此接口仅在自动化测试脚本中使用。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 组件树及组件属性列表的JSON对象。组件中每个字段的含义请参考getInspectorInfo的返回值说明。 |
