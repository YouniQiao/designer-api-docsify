# device_meta.h

## 概述

GetDevice Info API

**库：** libdevice_meta_ndk.so

**系统能力：** SystemCapability.Startup.SystemInfo.Slim

**起始版本：** 26.0.1

**相关模块：** [DeviceMeta](capi-basic-services-kit-devicemeta.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [void OH_DeviceMeta_GetDeviceID(uint8_t \*deviceID, uint32_t \*deviceIdLen)](#oh_devicemeta_getdeviceid) | 读取设备ID。<br> 读取设备ID，长度大于32字节。 |

## 函数说明

### OH_DeviceMeta_GetDeviceID()

```c
void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)
```

**描述：**

读取设备ID。<br> 读取设备ID，长度大于32字节。

<!--Device-void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)--><!--Device-void OH_DeviceMeta_GetDeviceID(uint8_t *deviceID, uint32_t *deviceIdLen)-End-->

**系统能力：** SystemCapability.Startup.SystemInfo.Slim

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint8_t \*deviceID | 【out】指针类型，指向获取到的设备ID。需要提前申请空间。 |
| uint32_t \*deviceIdLen | [out]deviceID不能小于32字节。 |


