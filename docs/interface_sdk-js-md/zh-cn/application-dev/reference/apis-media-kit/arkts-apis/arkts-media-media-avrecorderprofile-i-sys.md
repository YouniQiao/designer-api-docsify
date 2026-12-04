# AVRecorderProfile（系统接口）

```TypeScript
interface AVRecorderProfile
```

音视频录制配置参数。

**起始版本：** 9

<!--Device-media-interface AVRecorderProfile--><!--Device-media-interface AVRecorderProfile-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

## 音频参数配置对照表

此处提供音频参数配置的对照表，每项的具体释义，可查看下述字段解释。

|编码格式|封装格式|采样率|比特率|声道数|  
|----|----|----|----|----|  
|AUDIO_AAC|MP4,M4A|[8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000, 64000, 88200, 96000]|[32000-500000]|[1-2]|  
|AUDIO_MP3|MP3|[8000, 11025, 12000, 16000, 22050, 24000, 32000, 44100, 48000]|<br>- 采样率使用16000以下时，对应比特率范围为[8000, 16000, 32000, 40000, 48000, 56000, 64000]。<br>- 采样率使用16000~32000时对应的比特率范围为[8000, 16000, 32000, 40000, 48000, 56000, 64000, 80000, 96000, 112000, 128000, 160000]。<br>- 采样率使用32000以上时对应的比特率范围为[32000, 40000, 48000, 56000, 64000, 80000, 96000, 112000, 128000, 160000, 192000, 224000, 256000, 320000]。|[1-2]|  
|AUDIO_G711MU|WAV|[8000]|[64000]|[1]|  
|AUDIO_AMR_NB<sup>18+</sup> |AMR|[8000]|[4750, 5150, 5900, 6700, 7400, 7950, 10200, 12200]|[1]|  
|AUDIO_AMR_WB<sup>18+</sup> |AMR|[16000]|[6600, 8850, 12650, 14250, 15850, 18250, 19850, 23050, 23850]|[1]|

## 导入模块

```TypeScript
import { media } from '@kit.MediaKit';
```

## enableRoi

```TypeScript
enableRoi?: boolean
```

视频录制场景，是否启用ROI编码，仅在输入buffer携带随帧ROI信息时才生效。<br>1.true/不赋值：启用ROI编码，编码器会使用buffer内的ROI信息做码率优化；<br>2.false：关闭ROI编码，即使输入Buffer携带ROI信息，编码器也忽略该ROI数据，按普通策略编码。<br>默认值：true

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-AVRecorderProfile-enableRoi?: boolean--><!--Device-AVRecorderProfile-enableRoi?: boolean-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVRecorder

**系统接口：** 此接口为系统接口。
