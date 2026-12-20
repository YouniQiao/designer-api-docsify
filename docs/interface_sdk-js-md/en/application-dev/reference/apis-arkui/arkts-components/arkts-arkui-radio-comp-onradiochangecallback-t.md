# OnRadioChangeCallback

```TypeScript
declare type OnRadioChangeCallback = (isChecked: boolean) => void
```

Callback of radio box selection status changes event.

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-unnamed-declare type OnRadioChangeCallback = (isChecked: boolean) => void--><!--Device-unnamed-declare type OnRadioChangeCallback = (isChecked: boolean) => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| isChecked | boolean | Yes | New selected status of the radio button after the selection state changes.<br>The value **true** indicates that the radio button changes from unselected to selected, and **false** indicates that the radio button changes from selected to unselected. |
