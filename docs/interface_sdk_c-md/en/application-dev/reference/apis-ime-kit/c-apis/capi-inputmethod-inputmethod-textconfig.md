# InputMethod_TextConfig

```c
typedef struct InputMethod_TextConfig InputMethod_TextConfig
```

## Overview

Structure for configuring the text input behavior of the text box. The text box transfers core input rules to the input method framework. The input method framework executes the corresponding input behavior based on the configuration. Input attributes(such as the input type and text format) can meet input requirements in different scenarios and improve user input experience. They are applicable to text input scenarios that require refined control of input behavior. This structure is of the opaque type. The caller cannot directly access its internal members and can perform operations only through the function interface provided by this module. <br> <br>Use of the structure: <br>InputMethod_TextConfig carries the configuration information of the edit box, including the input type, enter key type, pre-screen support, selection range, cursor information, avoidance information, and window. ID, placeholder text, abilityName, etc. The configuration information is stored in the [OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h..This parameter is used in *md#oh_texteditorproxy_gettextconfigfunc) callback. Developers need to configure config in the callback. Set configuration items. The input method framework adjusts the keyboard layout and input behavior accordingly. <br> <br>Inclusion relationship: <br>InputMethod_TextConfig contains the following substructure information:<br>

- [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md): cursor information, including the cursor position and height. [OH_TextConfig_GetCursorInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo), which is returned by outputting dual pointers Writable borrowing view with embedded cursor information, no new object allocated, no transfer of ownership.<br>
- [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md): avoidance information, including the location and ruler of the avoidance area. inches. Available via [OH_TextConfig_GetTextAvoidInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo) Get, return a writable borrowable view with embedded avoidance information by outputting double pointers, without allocating new objects and transferring ownership. <br> <br>Related functions: <br><br>
- Create/Destroy functions:

| Function | Description |
| -- | -- |
| [OH_TextConfig_Create()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_create) |Create a new InputMethod_TextConfig instance.|
| [OH_TextConfig_Destroy()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_destroy) |Destroy a InputMethod_TextConfig instance.|

<br>-Set function (Set*):

| Function | Description |
| -- | -- |
| [OH_TextConfig_SetInputType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setinputtype) |Set text Type of the text box in the configuration information.|
| [OH_TextConfig_SetEnterKeyType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setenterkeytype) |Set Set the Enter key function type in the text configuration information.|
| [OH_TextConfig_SetPreviewTextSupport()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setpreviewtextsupport) | Sets the pre-screen support.|
| [OH_TextConfig_SetSelection()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setselection) |Set selected Text Range.|
| [OH_TextConfig_SetWindowId()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setwindowid) |Set the window to which the window belongs. window ID.|
| [OH_TextConfig_SetPlaceholder()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setplaceholder) |Set Placeholder text information.|
| [OH_TextConfig_SetAbilityName()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setabilityname) |Setting abilityName information.|
| [OH_TextConfig_SetConsumeKeyEvents()](capi-inputmethod-text-config-capi-h.The *md#oh_textconfig_setconsumekeyevents) |sets whether the edit box has the capability of completely processing letters, characters, and function keys.The asterisk (*) is placed in the text configuration information. <br/>**Start version: ** 26.0. 0 |

<br>-Get function (Get*):

| Function | Description |
| -- | -- |
| [OH_TextConfig_GetInputType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getinputtype) |Obtain the input. Subrack type.|
| [OH_TextConfig_GetEnterKeyType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getenterkeytype) |Obtain Enter key function type.|
| [OH_TextConfig_IsPreviewTextSupported()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_ispreviewtextsupported) | Obtains whether pre-screen display is supported.|
| [OH_TextConfig_GetCursorInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo) |Obtain the light Label information(Returns a writable borrowable view of the embedded object by outputting a double pointer, without allocating a new object).|
| [OH_TextConfig_GetTextAvoidInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo) | Obtain avoidance information(Returns a writable borrowed view of an embedded object by outputting a double pointer, without allocating a new object).|
| [OH_TextConfig_GetSelection()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getselection) |Obtain the selection Range information.|
| [OH_TextConfig_GetWindowId()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getwindowid) |Obtain the window to which the window belongs. window ID.|
| [OH_TextConfig_GetPlaceholder()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getplaceholder) |Obtain Placeholder text information.|
| [OH_TextConfig_GetAbilityName()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getabilityname) |Obtain abilityName information.|
| [OH_TextConfig_GetConsumeKeyEvents()](capi-inputmethod-text-config-capi-h.The *md#oh_textconfig_getconsumekeyevents) | obtains whether the editing box in the text configuration has the capability of completely processing letters, characters, and function keys. <br/>**Start version: ** 26.0. 0 |

<br> <br>Handles and ownership: Only valid handles created by this API or borrowed handles provided by the framework can be used. Only independently created objects can be destroyed. The object provided by the callback and the child object view of TextConfig are borrowed objects. The provider returns IME_ERR_PARAMCHECK for unregistered or expired handles, The null parameter still returns an error according to the original rule. <br>Protection boundary: Life cycle check does not guarantee the thread safety of object members, nor does it identify all invalid addresses after address reuse. The pointer should be left empty after the object is destroyed. The callback object must not be retained after the callback ends.<br> *

<!--Device-typedef struct InputMethod_TextConfig InputMethod_TextConfig--><!--Device-typedef struct InputMethod_TextConfig InputMethod_TextConfig-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-ime-kit-inputmethod.md)

**Header file**: [inputmethod_text_config_capi.h](capi-inputmethod-text-config-capi-h.md)

