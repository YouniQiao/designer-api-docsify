# inputmethod_text_config_capi.h

## Overview

Provides methods for creating, destroying, reading, and writing the text box configuration information objects.

**File to Include**: <inputmethod/inputmethod_text_config_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-ime-kit-inputmethod.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) | InputMethod_TextConfig | Structure for configuring the text input behavior of the text box. The text box transfers core input rules to the input method framework. The input method framework executes the corresponding input behavior based on the configuration. Input attributes(such as the input type and text format) can meet input requirements in different scenarios and improve user input experience. They are applicable to text input scenarios that require refined control of input behavior. This structure is of the opaque type. The caller cannot directly access its internal members and can perform operations only through the function interface provided by this module. <br> <br>Use of the structure: <br>InputMethod_TextConfig carries the configuration information of the edit box, including the input type, enter key type, pre-screen support, selection range, cursor information, avoidance information, and window. ID, placeholder text, abilityName, etc. The configuration information is stored in the [OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h..This parameter is used in *md#oh_texteditorproxy_gettextconfigfunc) callback. Developers need to configure config in the callback. Set configuration items. The input method framework adjusts the keyboard layout and input behavior accordingly. <br> <br>Inclusion relationship: <br>InputMethod_TextConfig contains the following substructure information: <br>- [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md): cursor information, including the cursor position and height. [OH_TextConfig_GetCursorInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo), which is returned by outputting dual pointers Writable borrowing view with embedded cursor information, no new object allocated, no transfer of ownership. <br>- [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md): avoidance information, including the location and ruler of the avoidance area. inches. Available via [OH_TextConfig_GetTextAvoidInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo) Get, return a writable borrowable view with embedded avoidance information by outputting double pointers, without allocating new objects and transferring ownership. <br> <br>Related functions: <br> <br>- Create/Destroy functions: <br><br>\| Function \| Description \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_Create()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_create) \| Create a new InputMethod_TextConfig instance.\|<br>\| [OH_TextConfig_Destroy()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_destroy) \| Destroy a InputMethod_TextConfig instance.\| <br> <br>-Set function (Set*): <br><br>\| Function \| Description \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_SetInputType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setinputtype) \| Set text Type of the text box in the configuration information.\|<br>\| [OH_TextConfig_SetEnterKeyType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setenterkeytype) \| Set Set the Enter key function type in the text configuration information.\|<br>\| [OH_TextConfig_SetPreviewTextSupport()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setpreviewtextsupport) \| Sets the pre-screen support.\|<br>\| [OH_TextConfig_SetSelection()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setselection) \| Set selected Text Range.\|<br>\| [OH_TextConfig_SetWindowId()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setwindowid) \| Set the window to which the window belongs. window ID.\|<br>\| [OH_TextConfig_SetPlaceholder()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setplaceholder) \| Set Placeholder text information.\|<br>\| [OH_TextConfig_SetAbilityName()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setabilityname) \| Setting abilityName information.\|<br>\| [OH_TextConfig_SetConsumeKeyEvents()](capi-inputmethod-text-config-capi-h.The *md#oh_textconfig_setconsumekeyevents) \| sets whether the edit box has the capability of completely processing letters, characters, and function keys.The asterisk (*) is placed in the text configuration information. <br/>**Start version: ** 26.0. 0 \| <br> <br>-Get function (Get*): <br><br>\| Function \| Description \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_GetInputType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getinputtype) \| Obtain the input. Subrack type.\|<br>\| [OH_TextConfig_GetEnterKeyType()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getenterkeytype) \| Obtain Enter key function type.\|<br>\| [OH_TextConfig_IsPreviewTextSupported()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_ispreviewtextsupported) \| Obtains whether pre-screen display is supported.\|<br>\| [OH_TextConfig_GetCursorInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo) \| Obtain the light Label information(Returns a writable borrowable view of the embedded object by outputting a double pointer, without allocating a new object).\|<br>\| [OH_TextConfig_GetTextAvoidInfo()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo) \| Obtain avoidance information(Returns a writable borrowed view of an embedded object by outputting a double pointer, without allocating a new object).\|<br>\| [OH_TextConfig_GetSelection()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getselection) \| Obtain the selection Range information.\|<br>\| [OH_TextConfig_GetWindowId()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getwindowid) \| Obtain the window to which the window belongs. window ID.\|<br>\| [OH_TextConfig_GetPlaceholder()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getplaceholder) \| Obtain Placeholder text information.\|<br>\| [OH_TextConfig_GetAbilityName()](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getabilityname) \| Obtain abilityName information.\|<br>\| [OH_TextConfig_GetConsumeKeyEvents()](capi-inputmethod-text-config-capi-h.The *md#oh_textconfig_getconsumekeyevents) \| obtains whether the editing box in the text configuration has the capability of completely processing letters, characters, and function keys. <br/>**Start version: ** 26.0. 0 \| <br> <br>Handles and ownership: Only valid handles created by this API or borrowed handles provided by the framework can be used. Only independently created objects can be destroyed. The object provided by the callback and the child object view of TextConfig are borrowed objects. The provider returns IME_ERR_PARAMCHECK for unregistered or expired handles, The null parameter still returns an error according to the original rule. <br>Protection boundary: Life cycle check does not guarantee the thread safety of object members, nor does it identify all invalid addresses after address reuse. The pointer should be left empty after the object is destroyed. The callback object must not be retained after the callback ends.<br> * |

### Functions

| Name | Description |
| -- | -- |
| [InputMethod_TextConfig \*OH_TextConfig_Create(void)](#oh_textconfig_create) | Creates an [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. |
| [void OH_TextConfig_Destroy(InputMethod_TextConfig \*config)](#oh_textconfig_destroy) | Destroy a [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. The config pointer cannot be used after being destroyed. You are advised to set the pointer to NULL to avoid misuse. <br> <br> Usage scenario: This function is invoked to release resources when the TextConfig object is no longer needed. <br> <br> Effect: The config object is released and its internal resources are reclaimed. After that, no function can be invoked through the config pointer. <br> <br>Lifecycle Management: used with [OH_TextConfig_Create()](#oh_textconfig_create). An instance can be destroyed only once. If the value of config is NULL, the function does not perform any processing. <br>Only independently created objects can be destroyed. Framework callbacks provide borrowed objects that cannot be destroyed even during callback execution. Destroy requests for borrowed or unregistered objects are rejected and logged. |
| [InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig \*config, InputMethod_TextInputType inputType)](#oh_textconfig_setinputtype) | Sets the text box type. |
| [InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig \*config, InputMethod_EnterKeyType enterKeyType)](#oh_textconfig_setenterkeytype) | Sets the Enter key type. |
| [InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig \*config, bool supported)](#oh_textconfig_setpreviewtextsupport) | Sets the text preview feature. |
| [InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig \*config, int32_t start, int32_t end)](#oh_textconfig_setselection) | Sets the selected text area. |
| [InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig \*config, int32_t windowId)](#oh_textconfig_setwindowid) | Sets the window ID. |
| [InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig \*config, const char16_t \*placeholder, size_t length)](#oh_textconfig_setplaceholder) | Sets the placeholder text. |
| [InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig \*config, const char16_t \*abilityName, size_t length)](#oh_textconfig_setabilityname) | Set abilityName in the text configuration information. AbilityName is used to identify the ability to which an edit box belongs. The input method perceives the service scenario of the edit box based on the abilityName. <br> <br>Application scenario: Set the name of the authority to which the edit box belongs in the GetTextConfigFunc callback. <br> <br>Effect after use: After the setting is successful, the input method perceives the service scenario of the edit box based on the setting.<br> * |
| [InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig \*config, bool consumeKeyEvents)](#oh_textconfig_setconsumekeyevents) | Set whether the editor supports consuming key events into TextConfig. |
| [InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig \*config, InputMethod_TextInputType \*inputType)](#oh_textconfig_getinputtype) | Obtains the text box type. |
| [InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig \*config, InputMethod_EnterKeyType \*enterKeyType)](#oh_textconfig_getenterkeytype) | Obtains the Enter key type. |
| [InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig \*config, bool \*supported)](#oh_textconfig_ispreviewtextsupported) | Obtains whether the text preview feature is supported. |
| [InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig \*config, InputMethod_CursorInfo \*\*cursorInfo)](#oh_textconfig_getcursorinfo) | Obtains the cursor information in the text configuration information. This interface uses double pointer parameters. The [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object is returned from the internal memory allocated by the function. <br> <br>Application scenario: This function is called when you need to read the set cursor information. <br> <br>Effect: After the function is invoked successfully, cursorInfo points to the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object allocated by the function, including the cursor position and height. <br> <br>Memory management: cursorInfo is a dual pointer(output pointer). The function allocates memory to create the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object and returns the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object through this parameter. The returned [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object must be released by calling [OH_CursorInfo_Destroy()](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) after it is used. Otherwise, memory leakage occurs. Do not use free to directly release the file.<br> * |
| [InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig \*config, InputMethod_TextAvoidInfo \*\*avoidInfo)](#oh_textconfig_gettextavoidinfo) | Obtains the avoidance information in the text configuration information. This interface uses double pointer parameters. The [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object is returned from the internal memory allocated by the function. <br> <br>Application scenario: This function is invoked when the configured avoidance information needs to be read. <br> <br>Effect after the function is invoked successfully, avoidInfo points to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object allocated by the function, including the position and size of the avoidance area. <br> <br>Memory management: avoidInfo is a double pointer(output pointer). The function allocates memory to create the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object and returns the object through this parameter. The returned [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object must be released by calling [OH_TextAvoidInfo_Destroy()](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy) after it is used. Otherwise, memory leakage occurs. Do not use free to directly release the file.<br> * |
| [InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig \*config, int32_t \*start, int32_t \*end)](#oh_textconfig_getselection) | Obtains the selected text area. |
| [InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig \*config, int32_t \*windowId)](#oh_textconfig_getwindowid) | Obtains the window ID. |
| [InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig \*config, char16_t \*placeholder, size_t \*length)](#oh_textconfig_getplaceholder) | Obtains the placeholder text. |
| [InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig \*config, char16_t \*abilityName, size_t \*length)](#oh_textconfig_getabilityname) | Obtains the ability name. |
| [InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig \*config, bool \*consumeKeyEvents)](#oh_textconfig_getconsumekeyevents) | Get whether the editor supports consuming key events from TextConfig. |

## Function description

### OH_TextConfig_Create()

```c
InputMethod_TextConfig *OH_TextConfig_Create(void)
```

**Description**

Creates an [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance.

<!--Device-InputMethod_TextConfig *OH_TextConfig_Create(void)--><!--Device-InputMethod_TextConfig *OH_TextConfig_Create(void)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_TextConfig \*](capi-inputmethod-inputmethod-textconfig.md) | If the operation is successful, a pointer to the created [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance is returned. <br>If the operation failed, **NULL** is returned, which may be caused by insufficient application address space. |

### OH_TextConfig_Destroy()

```c
void OH_TextConfig_Destroy(InputMethod_TextConfig *config)
```

**Description**

Destroy a [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. The config pointer cannot be used after being destroyed. You are advised to set the pointer to NULL to avoid misuse. <br> <br> Usage scenario: This function is invoked to release resources when the TextConfig object is no longer needed. <br> <br> Effect: The config object is released and its internal resources are reclaimed. After that, no function can be invoked through the config pointer. <br> <br>Lifecycle Management: used with [OH_TextConfig_Create()](#oh_textconfig_create). An instance can be destroyed only once. If the value of config is NULL, the function does not perform any processing. <br>Only independently created objects can be destroyed. Framework callbacks provide borrowed objects that cannot be destroyed even during callback execution. Destroy requests for borrowed or unregistered objects are rejected and logged.

<!--Device-void OH_TextConfig_Destroy(InputMethod_TextConfig *config)--><!--Device-void OH_TextConfig_Destroy(InputMethod_TextConfig *config)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Input pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance to be destroyed. If NULL is input, the function does not perform any processing and does not break down. The pointer becomes invalid after being destroyed. You are advised to set it to NULL. Note: The memory of the config parameter provided by the GetTextConfigFunc callback framework is managed by the framework. After the callback is returned, the memory is automatically released and cannot be destroyed by calling Destroy inside or outside the callback framework. |

### OH_TextConfig_SetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)
```

**Description**

Sets the text box type.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) inputType | Input type of the text box. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>IME_ERR_OK = 0: success. </li> <li>IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired. </li> <li>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)
```

**Description**

Sets the Enter key type.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enterKeyType | Enter key type. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetPreviewTextSupport()

```c
InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)
```

**Description**

Sets the text preview feature.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| bool supported | Whether text preview is supported. **true**: Text preview is supported. **false**: Text preview is not supported. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)
```

**Description**

Sets the selected text area.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| int32_t start | Start position of the selected text. |
| int32_t end | End position of the selected text. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)
```

**Description**

Sets the window ID.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| int32_t windowId | Window ID of the application bound to the input method. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)
```

**Description**

Sets the placeholder text.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. |
| const char16_t \*placeholder | Pointer to a UTF-16 encoded double-byte string. If a null pointer is passed, the placeholder text is an empty string. |
| size_t length | Number of elements in the memory to which **placeholder** points, including the null character of the double-byte string.1. If **length** is **0**, the placeholder text is an empty string.2. The maximum length of UTF-16 encoding is 255 characters (the null character of the string is not included in the count). If the length exceeds 255 characters, the extra characters will be truncated. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): <ul> <li>IME_ERR_OK = 0: success. </li> <li>IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired. </li> <li>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)
```

**Description**

Set abilityName in the text configuration information. AbilityName is used to identify the ability to which an edit box belongs. The input method perceives the service scenario of the edit box based on the abilityName. <br> <br>Application scenario: Set the name of the authority to which the edit box belongs in the GetTextConfigFunc callback. <br> <br>Effect after use: After the setting is successful, the input method perceives the service scenario of the edit box based on the setting.<br> *

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Input pointer to the TextConfig instance whose value is to be set. Cannot be NULL. |
| const char16_t \*abilityName | Input pointer to a UTF-16-encoded double-byte string. If the NULL pointer is transferred, the abilityName is set to a null string. The function reads only this data. |
| size_t length | Number of UTF-16 characters(excluding the end character) pointed to by the abilityName pointer. This is an input parameter. Value range: 0–127. 1. If the length is 0, the abilityName is set to an empty string. 2. The maximum length of the UTF-16 code is 127 characters(excluding the end character). If the length exceeds 127 characters, the length will be truncated. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): <ul> <li>IME_ERR_OK = 0: success. </li> <li>IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired. </li> <li>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_SetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)
```

**Description**

Set whether the editor supports consuming key events into TextConfig.

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Represents a pointer to an [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance which will be set. |
| bool consumeKeyEvents | Indicates whether the editor supports consuming key events. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)
```

**Description**

Obtains the text box type.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) \*inputType | Pointer to the [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) instance. Input type of the text box. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or inputType is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)
```

**Description**

Obtains the Enter key type.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) \*enterKeyType | Pointer to the [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) instance. Enter key type of the text box. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or enterKeyType is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_IsPreviewTextSupported()

```c
InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)
```

**Description**

Obtains whether the text preview feature is supported.

<!--Device-InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)--><!--Device-InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. |
| bool \*supported | Whether text preview is supported. **true**: Text preview is supported. **false**: Text preview is not supported. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or supported is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetCursorInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)
```

**Description**

Obtains the cursor information in the text configuration information. This interface uses double pointer parameters. The [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object is returned from the internal memory allocated by the function. <br> <br>Application scenario: This function is called when you need to read the set cursor information. <br> <br>Effect: After the function is invoked successfully, cursorInfo points to the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object allocated by the function, including the cursor position and height. <br> <br>Memory management: cursorInfo is a dual pointer(output pointer). The function allocates memory to create the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object and returns the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object through this parameter. The returned [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object must be released by calling [OH_CursorInfo_Destroy()](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) after it is used. Otherwise, memory leakage occurs. Do not use free to directly release the file.<br> *

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] Input pointer to the TextConfig instance whose value is to be obtained. Cannot be NULL. |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) \*\*cursorInfo | [out] Output dual pointer, which cannot be NULL. The function internally allocates memory to create the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance and returns the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance through this double pointer. The returned object must be released by calling [OH_CursorInfo_Destroy()](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) after being used. Do not use free to release the returned object. Otherwise, memory leakage occurs. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or cursorInfo is NULL. </li> <li>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetTextAvoidInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)
```

**Description**

Obtains the avoidance information in the text configuration information. This interface uses double pointer parameters. The [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object is returned from the internal memory allocated by the function. <br> <br>Application scenario: This function is invoked when the configured avoidance information needs to be read. <br> <br>Effect after the function is invoked successfully, avoidInfo points to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object allocated by the function, including the position and size of the avoidance area. <br> <br>Memory management: avoidInfo is a double pointer(output pointer). The function allocates memory to create the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object and returns the object through this parameter. The returned [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object must be released by calling [OH_TextAvoidInfo_Destroy()](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy) after it is used. Otherwise, memory leakage occurs. Do not use free to directly release the file.<br> *

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] Input pointer, indicating text configuration information. Cannot be NULL. |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) \*\*avoidInfo | [out] Output dual pointer, which cannot be NULL. The function internally allocates memory to create the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance and returns the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance through this double pointer. The returned object must be released by calling [OH_TextAvoidInfo_Destroy()](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy) after being used. Do not use free to release the returned object. Otherwise, memory leakage occurs. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or avoidInfo is NULL. </li> <li>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)
```

**Description**

Obtains the selected text area.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. |
| int32_t \*start | Start position of the selected text. |
| int32_t \*end | End position of the selected text. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config, start, or end is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)
```

**Description**

Obtains the window ID.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. |
| int32_t \*windowId | Window ID of the application bound to the input method. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or windowId is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)
```

**Description**

Obtains the placeholder text.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] Input pointer to the TextConfig instance whose value is to be obtained. Cannot be NULL. |
| char16_t \*placeholder | [out] Output pointer, which is used to store the placeholder text information. The pointer memory is allocated and maintained by the caller. The two-step invoking strategy is adopted. For the first time, NULL can be transferred to obtain the actual length. The second transfer has enough memory allocated to get the complete content. A maximum of 255 UTF-16 characters(excluding the ending character) are supported. You are advised to reserve length + 1 element space to contain the ending character. |
| size_t \*length | [in/out] Input/output pointer, which is a placeholder for the length of the text information.(Unit: number of UTF-16 characters, excluding the end character) When used as an input parameter, this parameter indicates the available memory length to which placeholder points. A maximum of 255 characters are supported. When used as an output parameter, this parameter indicates the actual length of the placeholder text. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): <ul> <li>IME_ERR_OK = 0: success. </li> <li>IME_ERR_PARAMCHECK = 401: Parameter check failed. The possible cause is that placeholder is null or length is insufficient. In this case, length is set to the actual length. The object handle may also be unregistered or invalid. </li> <li>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. The value of config or length is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)
```

**Description**

Obtains the ability name.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] Input pointer to the TextConfig instance whose value is to be obtained. Cannot be NULL. |
| char16_t \*abilityName | [out] Output pointer, which is used to store abilityName. The memory of the pointer is allocated and maintained by the caller. The two-step invoking strategy is adopted. For the first time, NULL can be transferred to obtain the actual length. The second transfer has enough memory allocated to get the complete content. A maximum of 127 UTF-16 characters(excluding the ending character) are supported. You are advised to reserve length+1 element space during allocation. |
| size_t \*length | [in/out] Input/output pointer, length of abilityName(Unit: number of UTF-16 characters, excluding the end character) When this parameter is used as an input parameter, this parameter indicates the available memory length pointed to by abilityName. A maximum of 127 characters are supported. Actual length of abilityName when used as an output parameter. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): <ul> <li>IME_ERR_OK = 0: success. </li> <li>IME_ERR_PARAMCHECK = 401: The parameter check fails, or the object handle is not registered or invalid. </li> <li>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |

### OH_TextConfig_GetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)
```

**Description**

Get whether the editor supports consuming key events from TextConfig.

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)-End-->

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | Represents a pointer to an [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance which will be get from. |
| bool \*consumeKeyEvents | Indicates whether the editor supports consuming key events. |

**Returns**:

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Returns a specific error code. <ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates success. </li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or invalid. </li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The value of config or consumeKeyEvents is NULL. </li> <li>For details about the error code, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). </li> </ul> |


