# http_interceptor_type.h

## Overview

Defines the data structures for the C APIs of the global HTTP interceptor module, including the interceptor request/response header information, HTTP request/response data packet structure, interceptor configuration information, and related enum types and function pointers.

**Library**: libhttp_interceptor.so

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

**Related module**: [netstack](capi-network-kit-netstack.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Http_PerformanceTimingInfo](capi-netstack-oh-http-performancetiminginfo.md) | OH_Http_PerformanceTimingInfo | Defines the performance time of each HTTP response phase, in milliseconds. You can use the [OH_Http_GetResponsePerformanceTimingInfo()](capi-http-interceptor-h.md#oh_http_getresponseperformancetiminginfo) interface to obtain the value from the interceptor processing function callback. <br>Value range: The type of all member variables is double. The time unit is ms. The value range is a real number greater than or equal to 0. The actual value depends on the request duration.<br>* |
| [OH_Http_Interceptor_Headers](capi-netstack-oh-http-interceptor-headers.md) | OH_Http_Interceptor_Headers | Defines a struct for the request/response header information of the interceptor. |
| [OH_Http_Interceptor_Request](capi-netstack-oh-http-interceptor-request.md) | OH_Http_Interceptor_Request | Defines a struct for the HTTP request data packet of the interceptor. |
| [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) | OH_Http_Interceptor_Response | Defines a struct for the HTTP response data packet of the interceptor. |
| [OH_Http_ConnectionExtraInfo](capi-netstack-oh-http-connectionextrainfo.md) | OH_Http_ConnectionExtraInfo | Defines the extra connection information of an HTTP response, same fields as the connectionExtraInfo of @ohos.net.http HttpResponse. |
| [OH_Http_Interceptor](capi-netstack-oh-http-interceptor.md) | OH_Http_Interceptor | Defines a struct for the configuration information of the global HTTP interceptor. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Http_TlsVersion](#oh_http_tlsversion) | OH_Http_TlsVersion | Defines the TLS version of the connection. |
| [OH_Interceptor_Stage](#oh_interceptor_stage) | OH_Interceptor_Stage | Defines an enum for the interceptor stages. |
| [OH_Interceptor_Type](#oh_interceptor_type) | OH_Interceptor_Type | Defines an enum for the interceptor types. |
| [OH_Interceptor_Result](#oh_interceptor_result) | OH_Interceptor_Result | Defines an enum for the interceptor results. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef OH_Interceptor_Result (\*OH_Http_InterceptorHandler)(OH_Http_Interceptor_Request \*request, OH_Http_Interceptor_Response \*response, int32_t \*isModified)](#oh_http_interceptorhandler) | OH_Http_InterceptorHandler | Defines the HTTP interceptor handler function. |

## Enum type description

### OH_Http_TlsVersion

```c
enum OH_Http_TlsVersion
```

**Description**

Defines the TLS version of the connection.

<!--Device-enum OH_Http_TlsVersion--><!--Device-enum OH_Http_TlsVersion-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_HTTP_TLS_VERSION_DEFAULT = 0 | Unknown TLS version: indicates that the TLS version has not been negotiated or cannot be determined. The default value is used. The TLS version of the plaintext HTTP connection is 0 by default.<br>**Since**: 26.1.0<br><!--Device-OH_HTTP_TLS_VERSION_DEFAULT = 0--><!--Device-OH_HTTP_TLS_VERSION_DEFAULT = 0-End--> |
| OH_HTTP_TLS_VERSION_1_0 = 4 | TLS 1.0.<br>**Since**: 26.1.0<br><!--Device-OH_HTTP_TLS_VERSION_1_0 = 4--><!--Device-OH_HTTP_TLS_VERSION_1_0 = 4-End--> |
| OH_HTTP_TLS_VERSION_1_1 = 5 | TLS 1.1.<br>**Since**: 26.1.0<br><!--Device-OH_HTTP_TLS_VERSION_1_1 = 5--><!--Device-OH_HTTP_TLS_VERSION_1_1 = 5-End--> |
| OH_HTTP_TLS_VERSION_1_2 = 6 | TLS 1.2.<br>**Since**: 26.1.0<br><!--Device-OH_HTTP_TLS_VERSION_1_2 = 6--><!--Device-OH_HTTP_TLS_VERSION_1_2 = 6-End--> |
| OH_HTTP_TLS_VERSION_1_3 = 7 | TLS 1.3.<br>**Since**: 26.1.0<br><!--Device-OH_HTTP_TLS_VERSION_1_3 = 7--><!--Device-OH_HTTP_TLS_VERSION_1_3 = 7-End--> |

### OH_Interceptor_Stage

```c
enum OH_Interceptor_Stage
```

**Description**

Defines an enum for the interceptor stages.

<!--Device-enum OH_Interceptor_Stage--><!--Device-enum OH_Interceptor_Stage-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

| Enum item | Description |
| -- | -- |
| OH_STAGE_REQUEST | The interceptor processes the request.<br>**Since**: 24<br><!--Device-OH_STAGE_REQUEST--><!--Device-OH_STAGE_REQUEST-End--> |
| OH_STAGE_RESPONSE | The interceptor processes the response.<br>**Since**: 24<br><!--Device-OH_STAGE_RESPONSE--><!--Device-OH_STAGE_RESPONSE-End--> |

### OH_Interceptor_Type

```c
enum OH_Interceptor_Type
```

**Description**

Defines an enum for the interceptor types.

<!--Device-enum OH_Interceptor_Type--><!--Device-enum OH_Interceptor_Type-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

| Enum item | Description |
| -- | -- |
| OH_TYPE_READ_ONLY | Read-only interceptor.<br>**Since**: 24<br><!--Device-OH_TYPE_READ_ONLY--><!--Device-OH_TYPE_READ_ONLY-End--> |
| OH_TYPE_MODIFY_NETWORK_KIT | Modifiable interceptor. Takes effect only for Network Kit HTTP requests.<br>**Since**: 26.0.0<br><!--Device-OH_TYPE_MODIFY_NETWORK_KIT--><!--Device-OH_TYPE_MODIFY_NETWORK_KIT-End--> |

### OH_Interceptor_Result

```c
enum OH_Interceptor_Result
```

**Description**

Defines an enum for the interceptor results.

<!--Device-enum OH_Interceptor_Result--><!--Device-enum OH_Interceptor_Result-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

| Enum item | Description |
| -- | -- |
| OH_CONTINUE | The processing continues.<br>**Since**: 24<br><!--Device-OH_CONTINUE--><!--Device-OH_CONTINUE-End--> |
| OH_ABORT | The processing is aborted.<br>**Since**: 24<br><!--Device-OH_ABORT--><!--Device-OH_ABORT-End--> |


## Function description

### OH_Http_InterceptorHandler()

```c
typedef OH_Interceptor_Result (*OH_Http_InterceptorHandler)(OH_Http_Interceptor_Request *request, OH_Http_Interceptor_Response *response, int32_t *isModified)
```

**Description**

Defines the HTTP interceptor handler function.

<!--Device-typedef OH_Interceptor_Result (*OH_Http_InterceptorHandler)(OH_Http_Interceptor_Request *request, OH_Http_Interceptor_Response *response, int32_t *isModified)--><!--Device-typedef OH_Interceptor_Result (*OH_Http_InterceptorHandler)(OH_Http_Interceptor_Request *request, OH_Http_Interceptor_Response *response, int32_t *isModified)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Http_Interceptor_Request](capi-netstack-oh-http-interceptor-request.md) \*request | Pointer to the HTTP request packet (valid only during the request phase). |
| [OH_Http_Interceptor_Response](capi-netstack-oh-http-interceptor-response.md) \*response | Pointer to the HTTP response packet (valid only during the response phase). |
| int32_t \*isModified | Pointer to whether the interceptor has modified the packet. This is invalid for **OH_TYPE_READ_ONLY** interceptors and can be set to **nullptr**.<br>- **0** indicates that no modification has been performed on the data.<br>- Non-0 values indicate that modification has been performed on the data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Interceptor_Result](capi-http-interceptor-type-h.md#oh_interceptor_result) | Interceptor processing result. <ul><li>**OH_CONTINUE**: continue processing</li> <li>**OH_ABORT**: abort processing</li></ul> |


