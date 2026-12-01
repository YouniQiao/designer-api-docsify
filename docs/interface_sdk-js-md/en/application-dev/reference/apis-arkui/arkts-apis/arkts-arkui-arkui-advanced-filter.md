# @ohos.arkui.advanced.Filter

The advanced filter component allows users to filter data with multiple criteria combined.
 It consists of a floating bar and filters therein. The floating bar can be expanded to reveal the filters,
 which come in a multi-line collapsible or multi-line list style. For added convenience,
 you can append an additional quick filter.

> **NOTE**
 >
 > - If the **Filter** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) and
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically generates an additional
 > \_\_Common\_\_ node and mounts the universal attributes and universal events on this node rather than
 > the **Filter** component itself. As a result, the configured universal attributes and universal events
 > may fail to take effect or behave as intended. For this reason, avoid using universal attributes
 > and events with the **Filter** component.

## Child Components

Not supported

## Modules to Import

```TypeScript
import { Filter, FilterParams, FilterResult, FilterType } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [FilterParams](arkts-arkui-arkui-advanced-filter-filterparams-c.md) | This parameter is used to define the input of each filtering dimension. |
| [FilterResult](arkts-arkui-arkui-advanced-filter-filterresult-c.md) | This parameter specifies the selection result of a filtering dimension. The index starts from 0. |

### Structs

| Name | Description |
| --- | --- |
| [Filter](arkts-arkui-arkui-advanced-filter-filter-s.md) | Declare Filter.The Filter is used in scenarios where multi-dimensional filtering is required. |

### Enums

| Name | Description |
| --- | --- |
| [FilterType](arkts-arkui-arkui-advanced-filter-filtertype-e.md) | Declare FilterType |
