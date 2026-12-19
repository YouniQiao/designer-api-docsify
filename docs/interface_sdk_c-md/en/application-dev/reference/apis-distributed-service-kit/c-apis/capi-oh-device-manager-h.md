# oh_device_manager.h

## Overview

Provides APIs to obtain information about trusted devices and local devices.

**File to Include**: <distributedhardware/device_manager/oh_device_manager.h>

**Library**: libdevicemanager_ndk.so

**System capability**: SystemCapability.DistributedHardware.DeviceManager

**Since**: 20

**Related module**: [DeviceManager](capi-distributed-service-kit-devicemanager.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_DeviceManager_GetLocalDeviceName(char \*\*localDeviceName, unsigned int &len)](#oh_devicemanager_getlocaldevicename) | Gets the display name of the local device. The device display name involves user privacy. A privacy statement must be provided to declare the usage of the device display name. This interface can be invoked only by C++. For C projects, use [OH_DeviceManager_GetLocalDeviceNameC()](capi-oh-device-manager-h.md#oh_devicemanager_getlocaldevicenamec). During migration, the len parameter is changed from reference to address(&len -> *len).(Deprecated) |
| [int32_t OH_DeviceManager_GetLocalDeviceNameC(char \*\*localDeviceName, unsigned int \*len)](#oh_devicemanager_getlocaldevicenamec) | Gets the display name of the local device. The device display name involves user privacy. A privacy statement must be provided to declare the usage of the device display name. |

## Function description

### OH_DeviceManager_GetLocalDeviceName()

```c
int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)
```

**Description**

Gets the display name of the local device. The device display name involves user privacy. A privacy statement must be provided to declare the usage of the device display name. This interface can be invoked only by C++. For C projects, use [OH_DeviceManager_GetLocalDeviceNameC()](capi-oh-device-manager-h.md#oh_devicemanager_getlocaldevicenamec). During migration, the len parameter is changed from reference to address(&len -> *len).

<!--Device-int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)--><!--Device-int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)-End-->

**System capability**: SystemCapability.DistributedHardware.DeviceManager

**Required permission**: ohos.permission.READ_LOCAL_DEVICE_NAME

**Since**: 20

**Deprecated**: 26.0.0

**Replaced by**: OH_DeviceManager_GetLocalDeviceNameC

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*\*localDeviceName | [out] indicates the address pointer of the display name string of the local device. Run delete[] to release memory(delete[] *localDeviceName;). If the application has the ohos.permission.READ_LOCAL_DEVICE_NAME permission, the device display name is returned. Otherwise, the default device name is returned. |
| unsigned int &len | [out] indicates the length of the display name of the local device, in bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Return the execution error code. For details about the definition of error codes, see [DeviceManager_ErrorCode](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode).<ul> <li>[ERR_OK](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the operation is successful. </li> <li>[DM_ERR_FAILED](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the function fails to be executed. </li> <li>[DM_ERR_OBTAIN_SERVICE](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the device management service fails to be obtained. </li> <li>[DM_ERR_OBTAIN_BUNDLE_NAME](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the bundle name fails to be obtained. </li> <li>[ERR_INVALID_PARAMETER](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the localDeviceName parameter is a null pointer or *localDeviceName is a non-null pointer. </li> </ul> |

### OH_DeviceManager_GetLocalDeviceNameC()

```c
int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)
```

**Description**

Gets the display name of the local device. The device display name involves user privacy. A privacy statement must be provided to declare the usage of the device display name.

<!--Device-int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)--><!--Device-int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)-End-->

**System capability**: SystemCapability.DistributedHardware.DeviceManager

**Required permission**: ohos.permission.READ_LOCAL_DEVICE_NAME

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*\*localDeviceName | [out] indicates the address pointer of the display name string of the local device. Run delete[] to release memory(delete[] *localDeviceName;). If the application has the ohos.permission.READ_LOCAL_DEVICE_NAME permission, the device display name is returned. Otherwise, the default device name is returned. |
| unsigned int \*len | [out] Pointer to the address of the display name of the local device, in bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Return the execution error code. For details about the definition of error codes, see [DeviceManager_ErrorCode](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode).<ul> <li>[ERR_OK](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the operation is successful. </li> <li>[DM_ERR_FAILED](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the function fails to be executed. </li> <li>[DM_ERR_OBTAIN_SERVICE](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the device management service fails to be obtained. </li> <li>[DM_ERR_OBTAIN_BUNDLE_NAME](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the bundle name fails to be obtained. </li> <li>[ERR_INVALID_PARAMETER](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode): indicates that the localDeviceName parameter is a null pointer, *localDeviceName is a non-null pointer, or len is a null pointer. </li> </ul> |


