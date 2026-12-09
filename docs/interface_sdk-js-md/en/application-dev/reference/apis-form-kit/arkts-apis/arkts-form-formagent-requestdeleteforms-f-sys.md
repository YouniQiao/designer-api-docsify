# requestDeleteForms (System API)

## Modules to Import

```TypeScript
import { formAgent } from '@kit.FormKit';
```

## requestDeleteForms

```TypeScript
function requestDeleteForms(formIds: Array<string>): Promise<number>
```

Delete the card that has been added to the application.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-formAgent-function requestDeleteForms(formIds: Array<string>): Promise<number>--><!--Device-formAgent-function requestDeleteForms(formIds: Array<string>): Promise<number>-End-->

**System capability:** SystemCapability.Ability.Form

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| formIds | Array&lt;string&gt; | Yes | ID list of cards to be deleted. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;number&gt; | Promise object, which returns the number of cards that are successfully deleted. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [16500050](../errorcode-form.md#16500050-ipc-failure) | Possible cause IPC connection error. Such as the remote object does not exist. |
| [16501000](../errorcode-form.md#16501000-internal-function-error) | Possible cause internal functional error. |
| [16501001](../errorcode-form.md#16501001-widget-id-not-exist) | Some Id of the forms to be operated does not exist. |
| [16501003](../errorcode-form.md#16501003-widget-not-operatable) | Some form not belong to the current application. |
