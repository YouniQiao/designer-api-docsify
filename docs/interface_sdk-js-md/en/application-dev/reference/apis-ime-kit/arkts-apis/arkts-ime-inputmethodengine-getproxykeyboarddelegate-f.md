# getProxyKeyboardDelegate

## Modules to Import

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## getProxyKeyboardDelegate

```TypeScript
function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null
```

Common applications obtain [ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md) instances. The input method Extension cannot invoke this interface. Check whether the returned object is null before using it. <br> <br>The caller as the proxy input method can use the instance to subscribe to a physical keyboard event, text selection change event, and more.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null--><!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null-End-->

**System capability:** SystemCapability.MiscServices.InputMethodFramework

**Return value:**

| Type | Description |
| --- | --- |
| [ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md) &#124; null | **ProxyKeyboardDelegate** instance. null is returned if the proxy input method is not registered through [registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md), or if it has been deregistered through [unregisterInAppProxyIme](arkts-ime-inputmethodengine-unregisterinappproxyime-f.md). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12800028](../errorcode-inputmethod-framework.md#12800028-input-method-extension-call-not-allowed) | The input method extension is not allowed. |
