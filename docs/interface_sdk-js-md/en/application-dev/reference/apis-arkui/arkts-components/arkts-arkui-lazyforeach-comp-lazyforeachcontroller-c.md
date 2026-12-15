# LazyForEachController

```TypeScript
declare class LazyForEachController
```

Defines a controller of the **LazyForEach** component. You can bind the controller to the **LazyForEach** component through the **controller** field in [LazyForEachOptions](arkts-arkui-lazyforeach-comp-lazyforeachoptions-i.md) and call [clearCache](#clearcache) to clear the child components prebuilt by the **LazyForEach** component as needed.

> **NOTE:** 
> 
> 1. The controller is bound only when **LazyForEach** is created and does not support dynamic modification.
> 2. A controller can control only one **LazyForEach** component. If the controller is bound to another
> **LazyForEach**, the previous binding automatically becomes invalid, and the controller controls only the last
> bound component.

**Since:** 26.1.0

<!--Device-unnamed-declare class LazyForEachController--><!--Device-unnamed-declare class LazyForEachController-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## clearCache

```TypeScript
clearCache(): void
```

Clears the child components prebuilt by the **LazyForEach** component bound to this controller.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-LazyForEachController-clearCache(): void--><!--Device-LazyForEachController-clearCache(): void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## constructor

```TypeScript
constructor()
```

A constructor used to create a <em>LazyForEachController</em> object.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-LazyForEachController-constructor()--><!--Device-LazyForEachController-constructor()-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
