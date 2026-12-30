# ProtocolType

```TypeScript
enum ProtocolType
```

隐私协议类型的枚举，决定了隐私搜索的算法。

**起始版本：** 26.0.1

<!--Device-privacyComputation-enum ProtocolType--><!--Device-privacyComputation-enum ProtocolType-End-->

**系统能力：** SystemCapability.Security.Asset

## PIR_PROTOCOL

```TypeScript
PIR_PROTOCOL = 1
```

PIR协议（隐私信息检索）。检索数据集中与目标键匹配的附加值，不泄露键与检索到的值。

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-ProtocolType-PIR_PROTOCOL = 1--><!--Device-ProtocolType-PIR_PROTOCOL = 1-End-->

**系统能力：** SystemCapability.Security.Asset

## PSI_PROTOCOL

```TypeScript
PSI_PROTOCOL = 0
```

PSI协议（隐私集合求交）。判断目标元素是否存在于数据集中，不泄露元素与数据集内容。

**起始版本：** 26.0.1

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

<!--Device-ProtocolType-PSI_PROTOCOL = 0--><!--Device-ProtocolType-PSI_PROTOCOL = 0-End-->

**系统能力：** SystemCapability.Security.Asset
