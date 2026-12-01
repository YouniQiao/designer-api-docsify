# @ohos.arkui.Prefetcher(Prefetching)

Used in conjunction with **LazyForEach**, the **Prefetcher** module provides content prefetching capabilities for
 container components such as **List**, **Grid**, **WaterFlow**, and **Swiper** during scrolling, to enhance the user
 browsing experience.

> **NOTE**
 >
 > - The APIs of this module cannot be used in the Previewer.

## Supplementary Notes

You can also use the OpenHarmony third-party library[@netteam/prefetcher](https://ohpm.openharmony.cn/#/en/detail/@netteam%2Fprefetcher) to implement the prefetching functionality. This library provides additional APIs for more convenient and efficient data prefetching.

## Modules to Import

```TypeScript
import { IDataSourcePrefetching, IPrefetcher, BasicPrefetcher } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [BasicPrefetcher](arkts-arkui-arkui-prefetcher-basicprefetcher-c.md) | **BasicPrefetcher** is a fundamental implementation of **IPrefetcher**. It offers an intelligent data prefetching algorithm that decides the data items to prefetch based on real-time changes in the visible area on the screen and variations in the prefetch duration. It can also determine the prefetch requests to be canceled based on the user's scrolling actions. |

### Interfaces

| Name | Description |
| --- | --- |
| [IDataSourcePrefetching](arkts-arkui-arkui-prefetcher-idatasourceprefetching-i.md) | Extends the [IDataSource](../arkts-components/arkts-arkui-lazyforeach-comp-idatasource-i.md) API to provide a data source that can be prefetched. |
| [IPrefetcher](arkts-arkui-arkui-prefetcher-iprefetcher-i.md) | Provides the prefetching capability. It works with **LazyForEach** to prefetch data items when users swipe through container components such as **List** and **Grid**, improving user browsing experience. |
