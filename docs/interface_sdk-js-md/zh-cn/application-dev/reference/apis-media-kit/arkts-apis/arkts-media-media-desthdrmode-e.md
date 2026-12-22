# DestHDRMode

```TypeScript
enum DestHDRMode
```

定义转码目标文件的HDR格式。

**起始版本：** 26.1.0

<!--Device-media-enum DestHDRMode--><!--Device-media-enum DestHDRMode-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

## AUTO_HDR_VIVID

```TypeScript
AUTO_HDR_VIVID = 1
```

仅当源文件格式为HDR vivid时，目标文件格式为HDR vivid；其它情况下目标文件格式为SDR。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-DestHDRMode-AUTO_HDR_VIVID = 1--><!--Device-DestHDRMode-AUTO_HDR_VIVID = 1-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

## SDR

```TypeScript
SDR = 0
```

目标文件格式为SDR

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-DestHDRMode-SDR = 0--><!--Device-DestHDRMode-SDR = 0-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder
