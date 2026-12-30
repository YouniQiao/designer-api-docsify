# getProxyInputMethodAbility

## Modules to Import

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## getProxyInputMethodAbility

```TypeScript
function getProxyInputMethodAbility(): ProxyInputMethodAbility | null
```

Common applications obtain [ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md) instances. The input method Extension cannot invoke this interface. Check whether the returned object is null before using it. <br> <br>The caller as the proxy input method can use the obtained instance to subscribe to a input start event, and more.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-inputMethodEngine-function getProxyInputMethodAbility(): ProxyInputMethodAbility | null--><!--Device-inputMethodEngine-function getProxyInputMethodAbility(): ProxyInputMethodAbility | null-End-->

**System capability:** SystemCapability.MiscServices.InputMethodFramework

**Return value:**

| Type | Description |
| --- | --- |
| [ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md) &#124; null | **ProxyInputMethodAbility** instance. null is returned if the proxy input method is not registered through [registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md), or if it has been deregistered through [unregisterInAppProxyIme](arkts-ime-inputmethodengine-unregisterinappproxyime-f.md). |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [12800028](../errorcode-inputmethod-framework.md#12800028-input-method-extension-call-not-allowed) | The input method extension is not allowed. |
