# net_trafficfilter.h

## Overview

Declares the C APIs for network traffic filtering and redirection. This header file provides the APIs for creating and destroying a packet controller, registering packet callbacks, adding and clearing filtering rules, as well as creating and destroying a traffic redirector, and adding and clearing redirection rules. <br>It is applicable to scenarios where network packets need to be intercepted, filtered, and redirected at the system level.

**Library**: libnet_trafficfilter.so

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

**Related module**: [TrafficFilter](capi-network-kit-trafficfilter.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector\*\* redirector)](#oh_trafficfilter_createredirector) | Creates a traffic redirection instance for redirecting TCP traffic to a proxy server. [OH_TrafficFilter_DestroyRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector) must be called to release resources. If this function fails, no valid redirector is returned. |
| [int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector\* redirector)](#oh_trafficfilter_destroyredirector) | Destroys the redirection instance and releases related resources (including rules). The handle becomes invalid after the function is called. |
| [int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector\* redirector, const OH_TrafficFilter_RedirectRule\* rule)](#oh_trafficfilter_addredirectrule) | Adds a TCP traffic redirection rule to redirect matching traffic to the specified proxy server. To delete a redirection rule, call [OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule). |
| [int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector\* redirector)](#oh_trafficfilter_clearredirectrule) | Clears all redirection rules. |
| [int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector\* redirector, const OH_TrafficFilter_UdpTproxyRule\* rule)](#oh_trafficfilter_addudptproxyrule) | Add a UDP proxy redirection rule to transparently redirect matched UDP packets to the local listening socket of the redirection instance. After the rule is added successfully, [OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd) can be used to obtain the file descriptor of the transparent listening socket and receive redirection packets. To delete a rule, call [OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule). |
| [int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector\* redirector, int32_t\* fd)](#oh_trafficfilter_gettproxyfd) | Obtains the UDP transparent listening socket file descriptor of the redirected instance. The transparent listening socket is created after the first UDP redirection rule is added. The returned fd is a copy of the transparent socket of the redirect instance and is held by the caller. The caller must call close() to close the fd when it is no longer needed. When a redirection instance is destroyed, only the socket held by the instance is closed, but the FD copy returned by this API is not closed. The returned fd can be used to receive the redirected UDP packet through recvmsg(). The original destination address of the packet is obtained from the IP_ORIGDSTADDR or IPV6_ORIGDSTADDR auxiliary control message. |
| [int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo\* connection_info, OH_TrafficFilter_ProcessInfo\* process_info)](#oh_trafficfilter_queryprocess) | Queries the process information based on network connection. This function queries the process that starts the connection using the five-tuple connection information, including the source IP address, destination IP address, source port number, destination port number, and protocol type. |
| [int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController\* controller, const OH_TrafficFilter_FilterRule\* rule)](#oh_trafficfilter_addpacketrule) | Adds a packet filter rule. The conditions within a single [OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md) struct are in a logical AND relationship. Multiple rules added to the same [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) are in a logical OR relationship. To clear the filter rules, call [OH_TrafficFilter_ClearPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearpacketrule). |
| [int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_clearpacketrule) | Clears packet filter rules (clears all packet filter rules added to the controller handle). |
| [int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config\* config, OH_TrafficFilter_PacketController\*\* controller)](#oh_trafficfilter_createpacketcontroller) | Creates a packet controller instance. Creates a packet controller for intercepting and filtering network packets Resource Management: This instance occupies system resources. You must call [OH_TrafficFilter_DestroyPacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller) to release resources. If this function fails, no valid controller is returned. |
| [int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_destroypacketcontroller) | Destroys a packet controller instance. Destroys the controller instance and releases related resources (including rules). After the call, the handle becomes invalid. |
| [int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController\* controller, OH_TrafficFilter_PacketCallback callback, void\* userData)](#oh_trafficfilter_registerpacketcallback) | Registers a packet callback function. Registers a callback function to process intercepted packets. When a packet matches a filter rule, the callback is triggered. To release the callback, call [OH_TrafficFilter_UnregisterPacketCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_unregisterpacketcallback). |
| [int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_unregisterpacketcallback) | Unregisters the packet callback function. |
| [int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig \*config, OH_TrafficFilter_CaptureSession \*\*session)](#oh_trafficfilter_createcapturesession) | Create an off-line packet capture session to send copies of the packets that match the filtering conditions to the application process. The bypass packet capture session consists of a filtering rule and an independent kernel ring buffer. The bypass packet capture session is used to send copies of packets that match the filtering conditions to the application process without affecting the forwarding of original packets. After a session is created, filtering rules and ring buffers are created by the system. The file descriptors of the ring buffers are held and used by the system and are not provided to the caller. Packet capture records are sent through the [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback) registered callback. Resource management: Each session occupies a ring buffer slot. In the current version, the system supports a maximum of five sessions, and a single application UID(invoking party UID) supports a maximum of two concurrent sessions. [OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) must be invoked to release resources. Sessions do not automatically expire and occupy slots before being destroyed. The application process is reclaimed by the system after it exits. If the function fails, no valid session is returned. |
| [int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession \*session, const OH_TrafficFilter_CaptureConfig \*config)](#oh_trafficfilter_updatecaptureconfig) | Update the filtering rules for packet capture sessions. The UID, packet capture direction, protocol, maximum number of bytes that can be captured in each packet, source/destination IP address, port range, and interface index of a session can be updated. The session cannot be updated when it is started. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture. After a packet capture session is created, the pcapHeader configuration cannot be modified. If the new pcapHeader value is different from that when the session is created(the value of one pcapHeader is 0 and the value of the other pcapHeader is not 0), [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. |
| [int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession \*session, OH_TrafficFilter_CaptureCallback callback, void \*userData)](#oh_trafficfilter_registercapturecallback) | Registers the packet capture record callback. This callback is triggered each time a packet capture record is obtained from the ring buffer. This function is used to set the callback status of a session in the system. This function must be completed before [OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture) is called. Invoking this function repeatedly replaces the existing callback. When a session is started, the callback cannot be changed. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture. |
| [int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_unregistercapturecallback) | Callback for deregistering packet capture records. Deregisters the callback registered by [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback). After this interface is invoked, packet capture records are not sent to the callback.(The local accumulated records that are not sent are discarded when packet capture is stopped.) This function waits for the callback that is being executed to return(the upper limit of timeout is 3s). The callback cannot be blocked indefinitely or userData cannot be released during execution. After the function is returned, the callback is not invoked with the userData. When a session is started, you cannot log out of the callback. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture. |
| [int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_startcapture) | Start a packet capture session, read packet capture records from the kernel ring buffer, and send the records through callback. After startup, packet capture records are continuously read from the kernel ring buffer and sent through registered callbacks. The callback must have been registered with [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback) before starting, otherwise [OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. Stopped sessions can be started again. |
| [int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_stopcapture) | Stop the packet capture session. After the packet capture is stopped, the does not send packet capture records to the callback, and the local accumulated records that are not sent are discarded. Stopping a stopped session succeeds and no action is taken. |
| [int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_destroycapturesession) | Destroy the packet capture session, delete the filtering rule, and release the ring buffer slot. When a session is destroyed, the filtering rule is deleted, the system ring buffer slot is released, and the ring buffer file descriptor of the session is closed. The handle becomes invalid and cannot be used again. This function waits for the callback that is being executed to return. The timeout limit is 3s. The session cannot be destroyed when it is started. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture. |

## Function description

### OH_TrafficFilter_CreateRedirector()

```c
int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)
```

**Description**

Creates a traffic redirection instance for redirecting TCP traffic to a proxy server. [OH_TrafficFilter_DestroyRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector) must be called to release resources. If this function fails, no valid redirector is returned.

<!--Device-int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)--><!--Device-int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Resource release**: [OH_TrafficFilter_DestroyRedirector()](#oh_trafficfilter_destroyredirector)

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t group_id | Redirection link ID, which is a logical group ID within an app. Different **group_id** values can be used for multiple redirectors within the same app. Redirectors with the same **group_id** in different apps are automatically isolated. The value range is [[OH_TRAFFICFILTER_MIN_GROUP_ID](capi-net-trafficfilter-type-h.md#macros), [OH_TRAFFICFILTER_MAX_GROUP_ID](capi-net-trafficfilter-type-h.md#macros)]. If the value is out of this range, the function returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). |
| uint32_t priority | Priority, which determines the execution order among links with different **group_id** values. A smaller value indicates a higher priority. Note: The redirector priority is higher than the packet filter priority. The value range is [[OH_TRAFFICFILTER_MIN_PRIORITY](capi-net-trafficfilter-type-h.md#macros), [OH_TRAFFICFILTER_MAX_PRIORITY](capi-net-trafficfilter-type-h.md#macros)]. If the value is out of range, the function returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\*\* redirector | Output parameter. On success, it is the double pointer to the redirector handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): group_id already exists.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Invalid parameter.</li></ul> |

### OH_TrafficFilter_DestroyRedirector()

```c
int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)
```

**Description**

Destroys the redirection instance and releases related resources (including rules). The handle becomes invalid after the function is called.

<!--Device-int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)--><!--Device-int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The **redirector** value is **NULL**.</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The specified redirector handle is not found.</li></ul> |

### OH_TrafficFilter_AddRedirectRule()

```c
int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)
```

**Description**

Adds a TCP traffic redirection rule to redirect matching traffic to the specified proxy server. To delete a redirection rule, call [OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule).

<!--Device-int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |
| [const OH_TrafficFilter_RedirectRule](capi-trafficfilter-oh-trafficfilter-redirectrule.md)\* rule | Pointer to the redirection rule. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The **redirector** or **rule** value is **NULL**.</li> <li>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Too many rules added.</li></ul> |

### OH_TrafficFilter_ClearRedirectRule()

```c
int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)
```

**Description**

Clears all redirection rules.

<!--Device-int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)--><!--Device-int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The **redirector** value is NULL.</li></ul> |

### OH_TrafficFilter_AddUdpTproxyRule()

```c
int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)
```

**Description**

Add a UDP proxy redirection rule to transparently redirect matched UDP packets to the local listening socket of the redirection instance. After the rule is added successfully, [OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd) can be used to obtain the file descriptor of the transparent listening socket and receive redirection packets. To delete a rule, call [OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule).

<!--Device-int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | [in] OH_TrafficFilter_Redirector handle. Cannot be null. |
| [const OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md)\* rule | [in] UDP TPROXY redirection rule, which is described by [OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md). The value cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. <br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. <br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The redirector or rule is NULL, or the rule parameter is invalid. <br>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The number of rules exceeds the upper limit. <br>[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The TPROXY resource allocation or rule delivery fails, or the service is unavailable. |

### OH_TrafficFilter_GetTproxyFd()

```c
int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)
```

**Description**

Obtains the UDP transparent listening socket file descriptor of the redirected instance. The transparent listening socket is created after the first UDP redirection rule is added. The returned fd is a copy of the transparent socket of the redirect instance and is held by the caller. The caller must call close() to close the fd when it is no longer needed. When a redirection instance is destroyed, only the socket held by the instance is closed, but the FD copy returned by this API is not closed. The returned fd can be used to receive the redirected UDP packet through recvmsg(). The original destination address of the packet is obtained from the IP_ORIGDSTADDR or IPV6_ORIGDSTADDR auxiliary control message.

<!--Device-int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)--><!--Device-int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | [in] OH_TrafficFilter_Redirector handle. Cannot be null. |
| int32_t\* fd | [out] Output parameter. If the operation is successful, the UDP transparently listens to the socket file descriptor. If the operation fails, the value is – 1. The value cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. <br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The permission is missing, or the redirect instance does not belong to the caller. <br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The redirector or fd is NULL. <br>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - No redirect instance handle found. <br>[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - No UDP redirection rule is added. Failed to copy the transparent socket file descriptor or the service is unavailable. |

### OH_TrafficFilter_QueryProcess()

```c
int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)
```

**Description**

Queries the process information based on network connection. This function queries the process that starts the connection using the five-tuple connection information, including the source IP address, destination IP address, source port number, destination port number, and protocol type.

<!--Device-int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)--><!--Device-int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_TrafficFilter_ConnectionInfo](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)\* connection_info | Pointer to the input connection information. |
| [OH_TrafficFilter_ProcessInfo](capi-trafficfilter-oh-trafficfilter-processinfo.md)\* process_info | Pointer to the output process information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Invalid parameter.</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Process not found.</li></ul> |

### OH_TrafficFilter_AddPacketRule()

```c
int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)
```

**Description**

Adds a packet filter rule. The conditions within a single [OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md) struct are in a logical AND relationship. Multiple rules added to the same [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) are in a logical OR relationship. To clear the filter rules, call [OH_TrafficFilter_ClearPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearpacketrule).

<!--Device-int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] Pointer to the handle to the **OH_TrafficFilter_PacketController**. |
| [const OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md)\* rule | [in] Filter rule. Cannot be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **controller** or **rule** is NULL.</li> <li>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): More than 2000 rules are added.</li></ul> |

### OH_TrafficFilter_ClearPacketRule()

```c
int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)
```

**Description**

Clears packet filter rules (clears all packet filter rules added to the controller handle).

<!--Device-int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] Pointer to the handle to **OH_TrafficFilter_PacketController**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **controller** is NULL.</li></ul> |

### OH_TrafficFilter_CreatePacketController()

```c
int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)
```

**Description**

Creates a packet controller instance. Creates a packet controller for intercepting and filtering network packets Resource Management: This instance occupies system resources. You must call [OH_TrafficFilter_DestroyPacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller) to release resources. If this function fails, no valid controller is returned.

<!--Device-int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)--><!--Device-int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Resource release**: [OH_TrafficFilter_DestroyPacketController()](#oh_trafficfilter_destroypacketcontroller)

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t groupId | [in] Filter chain identifier. This is the logical group ID within the application. Multiple controllers in the same application can use different groupIds. The same group ID of different applications is automatically isolated. |
| uint32_t priority | [in] Priority(Determine the execution sequence of different groupId chains. The smaller the value, the earlier the execution.) |
| [const OH_TrafficFilter_Config](capi-trafficfilter-oh-trafficfilter-config.md)\* config | [in] Configuration parameters (can be NULL to use default configuration) |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\*\* controller | [out] Output parameter, <ul><li>the packet controller handle on success.</li></ul> |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - succeeded.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The groupId already exists. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The priority is invalid. </li> <li>[OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - NFQueue initialization failed. </li></ul> |

### OH_TrafficFilter_DestroyPacketController()

```c
int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)
```

**Description**

Destroys a packet controller instance. Destroys the controller instance and releases related resources (including rules). After the call, the handle becomes invalid.

<!--Device-int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] Pointer to the **OH_TrafficFilter_PacketController** handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **controller** is NULL.</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The specified controller handle is not found.</li></ul> |

### OH_TrafficFilter_RegisterPacketCallback()

```c
int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)
```

**Description**

Registers a packet callback function. Registers a callback function to process intercepted packets. When a packet matches a filter rule, the callback is triggered. To release the callback, call [OH_TrafficFilter_UnregisterPacketCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_unregisterpacketcallback).

<!--Device-int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)--><!--Device-int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] Pointer to the handle to the **OH_TrafficFilter_PacketController**. |
| [OH_TrafficFilter_PacketCallback](capi-net-trafficfilter-type-h.md#oh_trafficfilter_packetcallback) callback | [in] Callback function pointer. Cannot be NULL. |
| void\* userData | [in] Pointer to the user data (returned in the callback). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **controller** or **callback** is NULL.</li></ul> |

### OH_TrafficFilter_UnregisterPacketCallback()

```c
int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)
```

**Description**

Unregisters the packet callback function.

<!--Device-int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] Pointer to the handle to the **OH_TrafficFilter_PacketController**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **controller** is NULL.</li></ul> |

### OH_TrafficFilter_CreateCaptureSession()

```c
int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)
```

**Description**

Create an off-line packet capture session to send copies of the packets that match the filtering conditions to the application process. The bypass packet capture session consists of a filtering rule and an independent kernel ring buffer. The bypass packet capture session is used to send copies of packets that match the filtering conditions to the application process without affecting the forwarding of original packets. After a session is created, filtering rules and ring buffers are created by the system. The file descriptors of the ring buffers are held and used by the system and are not provided to the caller. Packet capture records are sent through the [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback) registered callback. Resource management: Each session occupies a ring buffer slot. In the current version, the system supports a maximum of five sessions, and a single application UID(invoking party UID) supports a maximum of two concurrent sessions. [OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) must be invoked to release resources. Sessions do not automatically expire and occupy slots before being destroyed. The application process is reclaimed by the system after it exits. If the function fails, no valid session is returned.

<!--Device-int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)--><!--Device-int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Resource release**: [OH_TrafficFilter_DestroyCaptureSession()](#oh_trafficfilter_destroycapturesession)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) \*config | [in] Packet capture configuration parameters. The value cannot be NULL. Run the memset command to clear the size field and set the size field. |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*\*session | [out] Output parameter. If the packet capture is successful, this parameter is the session handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The config or session is NULL, or the config field is invalid. (For example, the packet capture direction or protocol value is invalid, the address family of the source IP address is inconsistent with that of the destination IP address, and port filtering is configured for ICMP/ICMPv6.) NIC index [0, 65535]) </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - System global session limit reached (5) or maximum number of UID sessions for a single application (two). </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Internal error of the packet capture service (service unavailable, IPC invoking failure, or resource allocation failure) </li></ul> |

### OH_TrafficFilter_UpdateCaptureConfig()

```c
int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)
```

**Description**

Update the filtering rules for packet capture sessions. The UID, packet capture direction, protocol, maximum number of bytes that can be captured in each packet, source/destination IP address, port range, and interface index of a session can be updated. The session cannot be updated when it is started. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture. After a packet capture session is created, the pcapHeader configuration cannot be modified. If the new pcapHeader value is different from that when the session is created(the value of one pcapHeader is 0 and the value of the other pcapHeader is not 0), [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned.

<!--Device-int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)--><!--Device-int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |
| [const OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) \*config | [in] New packet capture configuration. The value cannot be NULL. Run the memset command to clear the size field and set the size field. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - If the session or config is NULL, the config field is invalid, The value of * or pcapHeader is different from that when the session is created (one is 0 and the other is not 0). </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is started and is invoked in the packet capture callback, or an internal error occurs in the packet capture service. </li></ul> |

### OH_TrafficFilter_RegisterCaptureCallback()

```c
int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)
```

**Description**

Registers the packet capture record callback. This callback is triggered each time a packet capture record is obtained from the ring buffer. This function is used to set the callback status of a session in the system. This function must be completed before [OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture) is called. Invoking this function repeatedly replaces the existing callback. When a session is started, the callback cannot be changed. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture.

<!--Device-int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)--><!--Device-int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Resource release**: [OH_TrafficFilter_UnregisterCaptureCallback()](#oh_trafficfilter_unregistercapturecallback)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |
| [OH_TrafficFilter_CaptureCallback](capi-net-trafficfilter-type-h.md#oh_trafficfilter_capturecallback) callback | [in] Callback function triggered when a record is captured. The value cannot be NULL. The callback function cannot be blocked infinitely.(The upper limit of timeout is 3s. The current data will be cleared after timeout.), and the next callback is not triggered before the previous callback is returned. |
| void \*userData | [in] User data sent back to the callback. This data is held by the caller and must remain valid until the callback is replaced, deregistered, or the session is destroyed and the corresponding ongoing callback is completed. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success, existing callbacks will be replaced. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session or callback is NULL. </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is started and is invoked in the packet capture callback, or an internal error occurs in the packet capture service. </li></ul> |

### OH_TrafficFilter_UnregisterCaptureCallback()

```c
int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)
```

**Description**

Callback for deregistering packet capture records. Deregisters the callback registered by [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback). After this interface is invoked, packet capture records are not sent to the callback.(The local accumulated records that are not sent are discarded when packet capture is stopped.) This function waits for the callback that is being executed to return(the upper limit of timeout is 3s). The callback cannot be blocked indefinitely or userData cannot be released during execution. After the function is returned, the callback is not invoked with the userData. When a session is started, you cannot log out of the callback. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture.

<!--Device-int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is NULL. </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is started and is invoked in the packet capture callback, or an internal error occurs in the packet capture service. </li></ul> |

### OH_TrafficFilter_StartCapture()

```c
int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)
```

**Description**

Start a packet capture session, read packet capture records from the kernel ring buffer, and send the records through callback. After startup, packet capture records are continuously read from the kernel ring buffer and sent through registered callbacks. The callback must have been registered with [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback) before starting, otherwise [OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. Stopped sessions can be started again.

<!--Device-int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is NULL. </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Session unregistered callback, session started, This API is invoked in the packet capture callback or an internal error occurs in the packet capture service. </li></ul> |

### OH_TrafficFilter_StopCapture()

```c
int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)
```

**Description**

Stop the packet capture session. After the packet capture is stopped, the does not send packet capture records to the callback, and the local accumulated records that are not sent are discarded. Stopping a stopped session succeeds and no action is taken.

<!--Device-int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. Stopping a stopped session also succeeds with no action. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is NULL. </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is never started and is invoked in the packet capture callback, or an internal error occurs in the packet capture service. </li></ul> |

### OH_TrafficFilter_DestroyCaptureSession()

```c
int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)
```

**Description**

Destroy the packet capture session, delete the filtering rule, and release the ring buffer slot. When a session is destroyed, the filtering rule is deleted, the system ring buffer slot is released, and the ring buffer file descriptor of the session is closed. The handle becomes invalid and cannot be used again. This function waits for the callback that is being executed to return. The timeout limit is 3s. The session cannot be destroyed when it is started. You need to invoke [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture) to stop packet capture.

<!--Device-int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Required permission**: ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] Packet capture session handle, which is created by using [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success. </li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission. </li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is NULL. </li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified session handle was not found. </li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The session is started and is invoked in the packet capture callback, or an internal error occurs in the packet capture service. </li></ul> |


