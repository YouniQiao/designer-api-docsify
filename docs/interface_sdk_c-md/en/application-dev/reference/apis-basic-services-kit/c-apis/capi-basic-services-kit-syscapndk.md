# SyscapNdk

## Overview

Provides APIs for querying system capabilities.

**System capability**: SystemCapability.Startup.SystemInfo

**Since**: 8

## Files

| Name | Description |
| -- | -- |
| [syscap_ndk.h](capi-syscap-ndk-h.md) | Provides the API for querying whether a single system capability (SystemCapability) is supported. You can query at runtime whether a device supports a specific system capability to implement differentiated feature adaptation. Typical use cases include adapting features to different device models, controlling feature degradation switches, and branching conditional features. This API is lightweight and efficient, helping you avoid crashes caused by calling APIs that the device does not support, and improving app compatibility and stability across different devices. |
