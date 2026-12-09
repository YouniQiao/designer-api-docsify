# RecommendedLabelClickedCallback

```TypeScript
export type RecommendedLabelClickedCallback = (recommendedLabel: RecommendedLabel) => void
```

Callback of the recommendation tag click event.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-unnamed-export type RecommendedLabelClickedCallback = (recommendedLabel: RecommendedLabel) => void--><!--Device-unnamed-export type RecommendedLabelClickedCallback = (recommendedLabel: RecommendedLabel) => void-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| recommendedLabel | [RecommendedLabel](arkts-medialibrary-file-photopickercomponent-recommendedlabel-c.md) | Yes | Recommendation tag clicked by a user. |
