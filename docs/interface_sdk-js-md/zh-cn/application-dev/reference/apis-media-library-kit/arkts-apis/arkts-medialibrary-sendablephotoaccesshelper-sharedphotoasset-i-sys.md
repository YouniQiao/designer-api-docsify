# SharedPhotoAsset（系统接口）

```TypeScript
interface SharedPhotoAsset extends lang.ISendable
```

定义共享图片资产。

**继承/实现关系：** SharedPhotoAsset extends [lang.ISendable](../../apis-arkts/arkts-apis/arkts-arkts-lang-isendable-i.md)

**起始版本：** 14

<!--Device-sendablePhotoAccessHelper-interface SharedPhotoAsset extends lang.ISendable--><!--Device-sendablePhotoAccessHelper-interface SharedPhotoAsset extends lang.ISendable-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { sendablePhotoAccessHelper } from '@kit.MediaLibraryKit';
```

## cameraShotKey

```TypeScript
cameraShotKey: string
```

图片资产相机拍摄信息。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-cameraShotKey: string--><!--Device-SharedPhotoAsset-cameraShotKey: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## data

```TypeScript
data: string
```

图片资产的路径数据。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-data: string--><!--Device-SharedPhotoAsset-data: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateAdded

```TypeScript
dateAdded: number
```

图片资产创建时间。单位为秒（s），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateAdded: number--><!--Device-SharedPhotoAsset-dateAdded: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateAddedMs

```TypeScript
dateAddedMs: number
```

最近修改时间，单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateAddedMs: number--><!--Device-SharedPhotoAsset-dateAddedMs: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateDay

```TypeScript
dateDay: string
```

图片资产创建日时间。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateDay: string--><!--Device-SharedPhotoAsset-dateDay: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateModified

```TypeScript
dateModified: number
```

图片资产最后修改时间。单位为秒（s），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateModified: number--><!--Device-SharedPhotoAsset-dateModified: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateModifiedMs

```TypeScript
dateModifiedMs: number
```

图片资产最后修改时间，单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateModifiedMs: number--><!--Device-SharedPhotoAsset-dateModifiedMs: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateMonth

```TypeScript
dateMonth: string
```

图片资产创建月份时间。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateMonth: string--><!--Device-SharedPhotoAsset-dateMonth: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateTaken

```TypeScript
dateTaken: number
```

图片资产拍照后存入本地时间。单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateTaken: number--><!--Device-SharedPhotoAsset-dateTaken: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateTrashed

```TypeScript
dateTrashed: number
```

图片资产被移入回收站的时长。单位为秒（s），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateTrashed: number--><!--Device-SharedPhotoAsset-dateTrashed: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateTrashedMs

```TypeScript
dateTrashedMs: number
```

图片资产被移入回收站的时长，单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateTrashedMs: number--><!--Device-SharedPhotoAsset-dateTrashedMs: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dateYear

```TypeScript
dateYear: string
```

图片资产创建年份时间。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-dateYear: string--><!--Device-SharedPhotoAsset-dateYear: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## displayName

```TypeScript
displayName: string
```

图片资产的显示名称。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-displayName: string--><!--Device-SharedPhotoAsset-displayName: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## duration

```TypeScript
duration: number
```

视频类型的图片资产时长。单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-duration: number--><!--Device-SharedPhotoAsset-duration: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## dynamicRangeType

```TypeScript
dynamicRangeType: DynamicRangeType
```

媒体文件的动态范围类型。

**类型：** [DynamicRangeType](arkts-medialibrary-sendablephotoaccesshelper-dynamicrangetype-e.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-dynamicRangeType: DynamicRangeType--><!--Device-SharedPhotoAsset-dynamicRangeType: DynamicRangeType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## fileId

```TypeScript
fileId: number
```

图片资产标识ID。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-fileId: number--><!--Device-SharedPhotoAsset-fileId: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## height

```TypeScript
height: number
```

图片资产的像素高度。单位为像素（px），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-height: number--><!--Device-SharedPhotoAsset-height: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## hidden

```TypeScript
hidden: boolean
```

图片资产是否隐藏。true表示已隐藏，false表示未隐藏，默认为false。

**类型：** boolean

**起始版本：** 14

<!--Device-SharedPhotoAsset-hidden: boolean--><!--Device-SharedPhotoAsset-hidden: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## isFavorite

```TypeScript
isFavorite: boolean
```

图片资源是否已被收藏。true表示已收藏，false表示未收藏，默认为false。

**类型：** boolean

**起始版本：** 14

<!--Device-SharedPhotoAsset-isFavorite: boolean--><!--Device-SharedPhotoAsset-isFavorite: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## lcdSize

```TypeScript
lcdSize: string
```

图片资产的lcd（Liquid Crystal Display）缩略图宽高信息。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-lcdSize: string--><!--Device-SharedPhotoAsset-lcdSize: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## mediaType

```TypeScript
mediaType: PhotoType
```

图片资产的媒体类型。

**类型：** [PhotoType](arkts-medialibrary-sendablephotoaccesshelper-phototype-e.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-mediaType: PhotoType--><!--Device-SharedPhotoAsset-mediaType: PhotoType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## movingPhotoEffectMode

```TypeScript
movingPhotoEffectMode: MovingPhotoEffectMode
```

动态照片效果模式。

**类型：** [MovingPhotoEffectMode](arkts-medialibrary-sendablephotoaccesshelper-movingphotoeffectmode-e-sys.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-movingPhotoEffectMode: MovingPhotoEffectMode--><!--Device-SharedPhotoAsset-movingPhotoEffectMode: MovingPhotoEffectMode-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## orientation

```TypeScript
orientation: number
```

图片资产的旋转角度。单位为度（°），取值应为[0, 359]内的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-orientation: number--><!--Device-SharedPhotoAsset-orientation: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## pending

```TypeScript
pending: boolean
```

图片资产是否是等待状态，true表示是等待状态，false表示解除等待状态，默认为false。

**类型：** boolean

**起始版本：** 14

<!--Device-SharedPhotoAsset-pending: boolean--><!--Device-SharedPhotoAsset-pending: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## position

```TypeScript
position: PositionType
```

图片资产存在位置。

**类型：** [PositionType](arkts-medialibrary-photoaccesshelper-positiontype-e.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-position: PositionType--><!--Device-SharedPhotoAsset-position: PositionType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## size

```TypeScript
size: number
```

图片资产文件大小。 单位为字节（Byte），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-size: number--><!--Device-SharedPhotoAsset-size: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## subtype

```TypeScript
subtype: PhotoSubtype
```

图片资产子类型。

**类型：** [PhotoSubtype](arkts-medialibrary-sendablephotoaccesshelper-photosubtype-e.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-subtype: PhotoSubtype--><!--Device-SharedPhotoAsset-subtype: PhotoSubtype-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## thmSize

```TypeScript
thmSize: string
```

图片资产的缩略图（Thumb）宽高信息。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-thmSize: string--><!--Device-SharedPhotoAsset-thmSize: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## thumbnailModifiedMs

```TypeScript
thumbnailModifiedMs: number
```

图片资产的缩略图状态改变时间，单位为毫秒（ms），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-thumbnailModifiedMs: number--><!--Device-SharedPhotoAsset-thumbnailModifiedMs: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## thumbnailReady

```TypeScript
thumbnailReady: boolean
```

图片资产的缩略图是否准备好。true表示已准备好，false表示未准备好，默认为false。

**类型：** boolean

**起始版本：** 14

<!--Device-SharedPhotoAsset-thumbnailReady: boolean--><!--Device-SharedPhotoAsset-thumbnailReady: boolean-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## thumbnailVisible

```TypeScript
thumbnailVisible: ThumbnailVisibility
```

图片资产缩略图的可见性。

**类型：** [ThumbnailVisibility](arkts-medialibrary-sendablephotoaccesshelper-thumbnailvisibility-e-sys.md)

**起始版本：** 14

<!--Device-SharedPhotoAsset-thumbnailVisible: ThumbnailVisibility--><!--Device-SharedPhotoAsset-thumbnailVisible: ThumbnailVisibility-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## title

```TypeScript
title: string
```

图片资产的标题。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-title: string--><!--Device-SharedPhotoAsset-title: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## uri

```TypeScript
uri: string
```

图片资产URI。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-uri: string--><!--Device-SharedPhotoAsset-uri: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## userComment

```TypeScript
userComment: string
```

图片资产的用户评论信息。

**类型：** string

**起始版本：** 14

<!--Device-SharedPhotoAsset-userComment: string--><!--Device-SharedPhotoAsset-userComment: string-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。

## width

```TypeScript
width: number
```

图片资产的像素宽度。单位为像素（px），取值应为≥0的整数。

**类型：** number

**起始版本：** 14

<!--Device-SharedPhotoAsset-width: number--><!--Device-SharedPhotoAsset-width: number-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**系统接口：** 此接口为系统接口。
