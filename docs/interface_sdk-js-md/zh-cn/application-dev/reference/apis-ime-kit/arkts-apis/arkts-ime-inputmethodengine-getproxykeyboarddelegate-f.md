# getProxyKeyboardDelegate

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## getProxyKeyboardDelegate

```TypeScript
function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null
```

普通应用获取[ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md)实例。输入法Extension不能调用此接口。使用返回对象前须检查是否为null。<br> <br>作为代理输入法的调用者可以使用实例订阅一个物理键盘事件，文本选择改变事件，以及更多。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null--><!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md) &#124; null | **ProxyKeyboardDelegate**实例。如果未通过[registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md)注册代理输入法，或已通过[unregisterInAppProxyIme](arkts-ime-inputmethodengine-unregisterinappproxyime-f.md)取消注册，则返回**null**。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12800028](../errorcode-inputmethod-framework.md#12800028-输入法extension不允许调用) | The input method extension is not allowed. |
