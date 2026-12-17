# @ohos.brightness(Screen Brightness)

The **brightness** module provides an API for setting the screen brightness.

> **NOTE:** 
> 
> - The APIs provided by this module are system APIs.

**Since:** 7

<!--Device-unnamed-declare namespace brightness--><!--Device-unnamed-declare namespace brightness-End-->

**System capability:** SystemCapability.PowerManager.DisplayPowerManager

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { brightness } from '@kit.BasicServicesKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [getAutoModeEnabled](arkts-basicservices-brightness-getautomodeenabled-f-sys.md#getautomodeenabled-1) | Checks whether the automatic brightness adjustment mode is enabled for the screen with ID 0. |
| [getAutoModeEnabled](arkts-basicservices-brightness-getautomodeenabled-f-sys.md#getautomodeenabled-2) | Checks whether the automatic brightness adjustment mode is enabled for the specified screen. |
| [isScreenFlashSupport](arkts-basicservices-brightness-isscreenflashsupport-f-sys.md#isscreenflashsupport-1) | Checks whether the device supports screen flash. |
| [offAutoModeChange](arkts-basicservices-brightness-offautomodechange-f-sys.md#offautomodechange-1) | Unsubscribes from automatic brightness adjustment mode change events. If the callback is not registered, no operation is performed. |
| [offAutoModeChangeByDisplayId](arkts-basicservices-brightness-offautomodechangebydisplayid-f-sys.md#offautomodechangebydisplayid-1) | Unsubscribes from automatic brightness adjustment mode change events. If the listener with the specified ID does not exist, no operation is performed. |
| [onAutoModeChange](arkts-basicservices-brightness-onautomodechange-f-sys.md#onautomodechange-1) | Subscribes to automatic brightness adjustment mode change events of the screen with ID 0. |
| [onAutoModeChangeByDisplayId](arkts-basicservices-brightness-onautomodechangebydisplayid-f-sys.md#onautomodechangebydisplayid-1) | Subscribes to automatic brightness adjustment mode change events of the specified screen. |
| [setAutoModeEnabled](arkts-basicservices-brightness-setautomodeenabled-f-sys.md#setautomodeenabled-1) | Sets whether to enable the automatic brightness adjustment mode for the screen with ID 0. |
| [setAutoModeEnabled](arkts-basicservices-brightness-setautomodeenabled-f-sys.md#setautomodeenabled-2) | Sets whether to enable the automatic brightness adjustment mode for the specified screen. |
| [setValue](arkts-basicservices-brightness-setvalue-f-sys.md#setvalue-1) | Sets the screen brightness. |
| [setValue](arkts-basicservices-brightness-setvalue-f-sys.md#setvalue-2) | Sets the screen brightness. This API is used for continuous brightness adjustment. To achieve a better performance, set **continuous** to **true** when you start, and set it to **false** after you finish. |
| [setValue](arkts-basicservices-brightness-setvalue-f-sys.md#setvalue-3) | Sets the screen brightness. This API is used for continuous brightness adjustment. To achieve a better performance, set **continuous** to **true** when you start, and set it to **false** after you finish. |
<!--DelEnd-->
