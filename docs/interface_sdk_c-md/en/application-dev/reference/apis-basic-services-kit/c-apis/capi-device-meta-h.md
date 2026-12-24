# device_meta.h

## Overview

GetDevice Info API

**Library**: libdevice_meta_ndk.so

**System capability**: SystemCapability.Startup.SystemInfo.Slim

**Since**: 26.0.1

**Related module**: [DeviceMeta](capi-basic-services-kit-devicemeta.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [void OH_DeviceMeta_GetDeviceID(uint8_t \*deviceID, uint32_t \*deviceIdLen)](#oh_devicemeta_getdeviceid) | Reads the device ID.<br> Reads the device ID, which contains more than 32 bytes. |

## Function description

### OH_DeviceMeta_GetDeviceID()

```c
void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)
```

**Description**

Reads the device ID.<br> Reads the device ID, which contains more than 32 bytes.

<!--Device-void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)--><!--Device-void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)-End-->

**System capability**: SystemCapability.Startup.SystemInfo.Slim

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint8_t \*deviceID | [out] Pointer to the obtained device ID. You need to apply for space in advance. |
| uint32_t \*deviceIdLen | [out] The value of deviceID cannot be less than 32 bytes. |


