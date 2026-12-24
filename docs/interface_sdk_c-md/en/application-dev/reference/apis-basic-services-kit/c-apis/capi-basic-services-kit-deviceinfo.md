# DeviceInfo

## Overview

Declares the APIs for querying terminal device information. This module provides the capability to obtain basic device information such as the device type, manufacturer, brand, model, and system version. It is applicable to scenarios that require adaptation based on device characteristics, device information statistics, or device management. These APIs obtain device information by reading system properties. The return value is a pointer to a constant string. The pointer points to the data stored in the system. The caller does not need to release the memory.

**System capability**: SystemCapability.Startup.SystemInfo

**Since**: 10

## Files

| Name | Description |
| -- | -- |
| [deviceinfo.h](capi-deviceinfo-h.md) | Declares the APIs for querying terminal device information. This module provides the capability to obtain basic device information such as the device type, brand, model, system version, security patch level, and unique device identifier. It is applicable to scenarios that require adaptation based on device characteristics, device information statistics, or device management. These APIs obtain device information by reading system properties. The return value is a pointer to a constant string. The pointer points to the data stored in the system. The caller does not need to release the memory. |
