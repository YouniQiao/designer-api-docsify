# FolderStack

FolderStack继承自Stack（层叠布局）控件，新增了<!--RP1-->折叠屏悬停<!--RP1End-->能力，通过在FolderStack的配置项[FolderStackOptions](arkts-arkui-folderstack-comp-folderstackoptions-i.md)的upperItems数组上设置子组件id，使相应子组件自动避让折叠屏折痕区后移到上半屏。FolderStack适用于双折叠设备的悬停态场景，如视频播放、视频会议等应用，实现视频画面自动移至上半屏、控制面板保留在下半屏的布局。该组件能解决双折叠设备适配问题，带来提升用户体验、简化开发者布局适配工作的收益。 
> **说明：** 
> 
> - 该组件的悬停态能力仅在窗口模式[WindowStatusType](../arkts-apis/arkts-arkui-window-windowstatustype-e.md)为全屏模式时生效：从API版本26.1.0开始，支持所有折叠设备；API版本26.1.0之前，仅支持<!--RP2-->双折叠<!--RP2End-->设备。可通过FoldStatus判断设备的折叠状态。
> 
> - 当该组件的父组件为if/else：条件渲染节点时，折叠屏悬停能力将会失效。
> 
> - folderStack如果不撑满页面全屏，作为普通Stack使用。
> 
> - FolderStack在非悬停态时布局效果参考Stack，在悬停态时默认撑满父容器。如果不撑满页面全屏，作为普通Stack使用。

## FolderStack

```TypeScript
FolderStack(options?: FolderStackOptions)
```

折叠屏悬停布局容器，继承自Stack，通过配置upperItems实现折叠屏悬停能力。当设备处于悬停态时，指定子组件自动移至上半屏，其他组件堆叠在下半屏。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-FolderStackInterface-(options?: FolderStackOptions): FolderStackAttribute--><!--Device-FolderStackInterface-(options?: FolderStackOptions): FolderStackAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [FolderStackOptions](arkts-arkui-folderstack-comp-folderstackoptions-i.md) | 否 | FolderStack的配置项，用于设置悬停态时需要移到上半屏的子组件。当需要使用折叠屏悬停能力时，通过upperItems数组指定子组件id；不传入时FolderStack作为普通Stack组件使用，不启用悬停能力，upperItems默认为空数组。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [FolderStackAttribute](arkts-arkui-folderstack-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [FolderStackOptions](arkts-arkui-folderstack-comp-folderstackoptions-i.md) | FolderStack悬停态配置项对象，用于描述悬停态状态下需要移到上半屏的子组件相关信息。 |
| [HoverEventParam](arkts-arkui-folderstack-comp-hovereventparam-i.md) | FolderStack悬停事件参数，例如设备折叠状态、是否悬停态、应用旋转角度和窗口模式枚举。 |
| [OnFoldStatusChangeInfo](arkts-arkui-folderstack-comp-onfoldstatuschangeinfo-i.md) | 折叠状态改变时的信息，仅在折痕区域方向为水平时生效。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnFoldStatusChangeCallback](arkts-arkui-folderstack-comp-onfoldstatuschangecallback-t.md) | 当折叠状态改变时触发的回调，仅在折痕区域方向为水平时生效。 |
| [OnHoverStatusChangeCallback](arkts-arkui-folderstack-comp-onhoverstatuschangecallback-t.md) | 当前设备的悬停状态改变时触发的回调。 |
| [WindowStatusType](arkts-arkui-folderstack-comp-windowstatustype-t.md) | 窗口模式枚举。 |
