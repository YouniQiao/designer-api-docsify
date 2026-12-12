# PhotoSelectResult

```TypeScript
class PhotoSelectResult
```

Defines information about the images or videos selected.

**Since:** 10

<!--Device-photoAccessHelper-class PhotoSelectResult--><!--Device-photoAccessHelper-class PhotoSelectResult-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## Modules to Import

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
```

## contextRecoveryInfo

```TypeScript
contextRecoveryInfo: ContextRecoveryInfo
```

When the user completes the selection, the returned photoSelectResult contains the contextRecoveryInfo for exiting the picker. The contextRecoveryInfo can be set to PhotoSelectOptions when the application starts the PhotoPicker next time for site recovery when the application exits the last time.

**Type:** [ContextRecoveryInfo](arkts-medialibrary-photoaccesshelper-contextrecoveryinfo-c.md)

**Since:** 21

**Atomic service API:** This API can be used in atomic services since API version 21.

<!--Device-PhotoSelectResult-contextRecoveryInfo: ContextRecoveryInfo--><!--Device-PhotoSelectResult-contextRecoveryInfo: ContextRecoveryInfo-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## isOriginalPhoto

```TypeScript
isOriginalPhoto: boolean
```

Whether the selected media file is the original image. **true** if yes, **false** otherwise. The default value is **false**.

**Type:** boolean

**Since:** 10

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-PhotoSelectResult-isOriginalPhoto: boolean--><!--Device-PhotoSelectResult-isOriginalPhoto: boolean-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## movingPhotoBadgeStates

```TypeScript
movingPhotoBadgeStates: Array<MovingPhotoBadgeStateType>
```

Returns the dynamic photo status array of the selected media file in the gallery. When isMovingPhotoBadgeShown is set to true, movingPhotoBadgeStates carries the dynamic photo status. Otherwise, movingPhotoBadgeStates is empty. Since API 26.1.0, this array corresponds to [assetUris](arkts-medialibrary-photoaccesshelper-galleryforminfo-i-sys.md#asseturis). If isShareAlbumSupported is not enabled, this parameter also corresponds to [photoUris](#photouris).

**Type:** Array&lt;[MovingPhotoBadgeStateType](arkts-medialibrary-photoaccesshelper-movingphotobadgestatetype-e.md)&gt;

**Since:** 22

**Atomic service API:** This API can be used in atomic services since API version 22.

<!--Device-PhotoSelectResult-movingPhotoBadgeStates: Array<MovingPhotoBadgeStateType>--><!--Device-PhotoSelectResult-movingPhotoBadgeStates: Array<MovingPhotoBadgeStateType>-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core

## photoUris

```TypeScript
photoUris: Array<string>
```

Returns the URI array of selected media files in the gallery. This URI array can be used only by invoking the [photoAccessHelper.getAssets](arkts-medialibrary-photoaccesshelper-photoaccesshelper-i.md#getassets-1) interface in temporary authorization mode. For details, see [Methods of Using Media File URIs](Methods of Using Media File URIs in ../../../file-management/user-file-uri-intro.md#). * * Note: * * If the resource is of the continuous photographing type, all resources of the continuous photographing group are returned. For details about how to determine whether the continuous photographing is a continuous photographing resource, see [Determining the continuous photographing resource by URI](../../../media/medialibrary/medialibrary-faqs/medialibrary-asset-judgment-faq.md# Determines the continuous photographing resource by URI). This field contains only the URI of the AssetType.DEFAULT asset. If the user selects an asset of another type, such as AssetType.SHARE, the URI of the asset is not returned. Use the field [assetUris](arkts-medialibrary-photoaccesshelper-galleryforminfo-i-sys.md#asseturis) to get the URI information for all selected assets.

**Type:** Array&lt;string&gt;

**Since:** 10

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-PhotoSelectResult-photoUris: Array<string>--><!--Device-PhotoSelectResult-photoUris: Array<string>-End-->

**System capability:** SystemCapability.FileManagement.PhotoAccessHelper.Core
