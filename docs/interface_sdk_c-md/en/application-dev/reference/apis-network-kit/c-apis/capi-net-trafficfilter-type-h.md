# net_trafficfilter_type.h

## Overview

Declares the common types and error codes required for network traffic filtering and redirection. This header file defines the matching condition structs for IP address, port, MAC address, interface, TCP flags, and connection tracking used in traffic filtering and redirection, the configuration structs for packet filtering rules, redirection rules, and NFQueue configuration, as well as the packet descriptor, packet processing decision, packet copy mode, and error codes returned by operations. <br>Applicable to constructing parameters and parsing return values when calling APIs such as [OH_TrafficFilter_CreateRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_createredirector) or [OH_TrafficFilter_CreatePacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_createpacketcontroller).

**Library**: libnet_trafficfilter.so

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

**Related module**: [TrafficFilter](capi-network-kit-trafficfilter.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) | OH_TrafficFilter_IPAddress | Defines an IP address in binary form, supporting both IPv4 and IPv6. |
| [OH_TrafficFilter_IPCidr](capi-trafficfilter-oh-trafficfilter-ipcidr.md) | OH_TrafficFilter_IPCidr | Defines the IP match value for Classless Inter-Domain Routing (CIDR) matching. |
| [OH_TrafficFilter_IPRange](capi-trafficfilter-oh-trafficfilter-iprange.md) | OH_TrafficFilter_IPRange | Defines the IP match value for range matching. |
| [OH_TrafficFilter_IPMulti](capi-trafficfilter-oh-trafficfilter-ipmulti.md) | OH_TrafficFilter_IPMulti | Defines the IP match value for multi-IP matching. |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) | OH_TrafficFilter_IPMatch | Defines the IP match condition. |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) | OH_TrafficFilter_InterfaceMatch | Defines the interface match condition. |
| [OH_TrafficFilter_PortRange](capi-trafficfilter-oh-trafficfilter-portrange.md) | OH_TrafficFilter_PortRange | Defines the port matching value for range matching. |
| [OH_TrafficFilter_PortMulti](capi-trafficfilter-oh-trafficfilter-portmulti.md) | OH_TrafficFilter_PortMulti | Defines the port matching value for multi-port matching. |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) | OH_TrafficFilter_PortMatch | Defines the port match condition. |
| [OH_TrafficFilter_ConnectionInfo](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) | OH_TrafficFilter_ConnectionInfo | Defines the connection information struct. It describes the five-tuple information of a network connection (source IP, destination IP, source port, destination port, and protocol type), which is used to query the process that initiates the connection. Initialization rule: Before calling [OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess), the caller must clear this struct to zero (for example, using **memset**), and then set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the struct allocated by the caller, which is usually **sizeof(OH_TrafficFilter_ConnectionInfo)**. Binary compatibility rule (ABI, that is, Application Binary Interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system determines which fields can be safely read based on [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is smaller than the minimum size required by the current interface, the interface returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, the extra fields are ignored. |
| [OH_TrafficFilter_ProcessInfo](capi-trafficfilter-oh-trafficfilter-processinfo.md) | OH_TrafficFilter_ProcessInfo | Defines the process information struct. Stores the process information returned by [OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess). Initialization rule: Before calling [OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess), the caller must clear this struct to zero (for example, using memset), and then set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the struct allocated by the caller, which is usually **sizeof(OH_TrafficFilter_ProcessInfo)**. Binary compatibility rule (ABI, that is, Application Binary Interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system uses [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to determine which output fields can be safely written. Only fields fully covered by [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) are written by the system. If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is smaller than the minimum size required to read the [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) field itself, the API returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, the extra fields are ignored. Output validity rule: When [OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess) returns [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode), the fields covered by [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) contain valid output values. When the API returns an error, the caller must not rely on the values of output fields other than [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md). |
| [OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md) | OH_TrafficFilter_UdpTproxyRule | UDP TPROXY redirection rule. <br>Initialization rule: Before the [OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule) structure is invoked, The caller must clear the structure (for example, memset). Set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the structure allocated by the caller, The value is usually sizeof(OH_TrafficFilter_UdpTproxyRule). <br>Binary compatibility rules (ABI, i.e. application binary interface, Ensure that the code compiled in the old and new versions can identify each other. Structure layout: The system uses [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to determine which fields can be safely read. If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is less than the minimum size required by the current interface, The interface returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, extra fields will be ignored. Fields added in later versions should be zero-initialized when not in use.<br>* |
| [OH_TrafficFilter_RedirectRule](capi-trafficfilter-oh-trafficfilter-redirectrule.md) | OH_TrafficFilter_RedirectRule | Defines the traffic redirection rule. Defines a TCP traffic redirection rule to redirect matching traffic to a specified proxy server. Initialization rule: Before calling [OH_TrafficFilter_AddRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule), the caller must clear this struct to zero (for example, using **memset**), and then set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the struct allocated by the caller, usually **sizeof(OH_TrafficFilter_RedirectRule)**. Binary compatibility rule (ABI, that is, application binary interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system determines which fields can be safely read based on [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is smaller than the minimum size required by the current API, the API returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, the extra fields are ignored. Failure rule: If [OH_TrafficFilter_AddRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule) returns an error, it is not guaranteed that the rule has been added or taken effect. The caller should check the return value before assuming that the rule has taken effect. |
| [OH_TrafficFilter_PacketDesc](capi-trafficfilter-oh-trafficfilter-packetdesc.md) | OH_TrafficFilter_PacketDesc | Defines the packet descriptor. |
| [OH_TrafficFilter_Config](capi-trafficfilter-oh-trafficfilter-config.md) | OH_TrafficFilter_Config | Defines the configuration struct of an NFQueue (a packet queuing channel in the Netfilter framework). Initialization rule: Before calling [OH_TrafficFilter_CreatePacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_createpacketcontroller), the caller must clear this struct to zero (for example, using **memset**), and then set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the struct allocated by the caller, which is usually **sizeof(OH_TrafficFilter_Config)**. Binary compatibility rule (ABI, that is, application binary interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system determines which fields can be safely read based on [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is smaller than the minimum size required by the current API, the API returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, the extra fields are ignored. |
| [OH_TrafficFilter_MACMatch](capi-trafficfilter-oh-trafficfilter-macmatch.md) | OH_TrafficFilter_MACMatch | Defines the MAC address matching condition. |
| [OH_TrafficFilter_TCPFlagsMatch](capi-trafficfilter-oh-trafficfilter-tcpflagsmatch.md) | OH_TrafficFilter_TCPFlagsMatch | Defines the TCP flag matching condition. It is valid only for the TCP protocol. |
| [OH_TrafficFilter_ConntrackMatch](capi-trafficfilter-oh-trafficfilter-conntrackmatch.md) | OH_TrafficFilter_ConntrackMatch | Defines the connection tracking match condition. |
| [OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md) | OH_TrafficFilter_FilterRule | Defines a packet filtering rule. The conditions within a single **OH_TrafficFilter_FilterRule** struct are in a logical AND relationship, and multiple rules added to the same **OH_TrafficFilter_PacketController** are in a logical OR relationship. Initialization rule: Before calling [OH_TrafficFilter_AddPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addpacketrule), the caller must clear this struct to zero (for example, using **memset**), and then set [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) to the actual size of the struct allocated by the caller, usually **sizeof(OH_TrafficFilter_FilterRule)**. Binary compatibility rule (ABI, that is, application binary interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system determines which fields can be safely read based on [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is smaller than the minimum size required by the current API, the API returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) is larger than the size known to the system, the extra fields are ignored. Failure rule: If [OH_TrafficFilter_AddPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addpacketrule) returns an error, it is not guaranteed that the rule has been added or taken effect. The caller should check the return value before assuming that the rule has taken effect. |
| [OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) | OH_TrafficFilter_CaptureConfig | Configure the packet capture session. A packet capture session consists of a filtering rule and an independent kernel ring buffer. The filtering rule and ring buffer are created by the system when [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession) is called. The file descriptor of the ring buffer is held and used by the system internally and is not provided to the caller. Packet capture records are delivered through the callback registered by [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback). After [OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture) is invoked to start packet capture, the internal consumption thread of the system delivers the records through the callback. The filter criteria consist of the UID, packet capture direction, protocol, source/destination IP address( single IP address), and source/destination port range. If the value of ifindex is not 0, only packets on the interface are matched. The packet capture direction and UID are matched by the system in the kernel(and isolated by system user). Other conditions are met.(Protocol, source/destination IP address, source/destination port range) Matches in the kernel. You can view all packets that pass through the mounting point of the kernel packet capture, including packets blocked by firewalls or network policies. The source/destination IP address must be a single IPv4 or IPv6 address. 0.0.0.0 or:: indicates any IP address. When both the source and destination IP addresses are specific addresses, they must have the same address family; otherwise, [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. ICMP/ICMPv6 does not support port filtering. When configuring ICMP/ICMPv6, all port fields must be set to 0. Otherwise, [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. UID selection(packet capture range): - When capturing all applications(full packet capture), set uid to UINT32_MAX. - Set uid to the UID of the specified application when fetching a specified application. - Only single-UID filtering is supported. UID range filtering is not supported. If uid is set to another value, only packets with this UID are matched. Initialization rule: Before calling [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession), the caller must clear the structure(for example, use memset), and then set size to the actual size of the structure allocated by the caller, which is usually sizeof( OH_TrafficFilter_CaptureConfig). Binary compatibility rules(ABI, that is, the application binary interface, ensures that the code compiled in the old and new versions can identify the structure layout of each other): The system determines which fields can be securely read by size. If size is less than the minimum size required by the current interface, the interface returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If the size is greater than the size known to the system, the extra fields are ignored. Fields added in later versions should be zero-initialized when not in use. |
| [OH_TrafficFilter_CaptureRecord](capi-trafficfilter-oh-trafficfilter-capturerecord.md) | OH_TrafficFilter_CaptureRecord | Indicates the packet capture record. A record corresponds to a captured packet(or its truncated part). The system uses the internal transmission header to store the filtering metadata such as the UID and direction, followed by the original IP data. The system peels off the internal transfer header and delivers the record through this structure. |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md) | OH_TrafficFilter_Redirector | Defines a traffic redirector. |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) | OH_TrafficFilter_PacketController | Defines the packet controller. |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) | OH_TrafficFilter_CaptureSession | Handle of the packet capture session. The handle is managed by the system. The caller cannot modify it, copy it to other processes, or release it. After [OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) is successfully called, the handle becomes invalid. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_TrafficFilter_ErrCode](#oh_trafficfilter_errcode) | OH_TrafficFilter_ErrCode | Defines the error codes for traffic filtering and redirection. |
| [OH_TrafficFilter_IPMatchType](#oh_trafficfilter_ipmatchtype) | OH_TrafficFilter_IPMatchType | Defines an IP match type. |
| [OH_TrafficFilter_IPFamily](#oh_trafficfilter_ipfamily) | OH_TrafficFilter_IPFamily | Defines an IP address family. |
| [OH_TrafficFilter_PortMatchType](#oh_trafficfilter_portmatchtype) | OH_TrafficFilter_PortMatchType | Defines a port match type. |
| [OH_TrafficFilter_HookPoint](#oh_trafficfilter_hookpoint) | OH_TrafficFilter_HookPoint | Enumerates the hook points, specifying where the rule takes effect in the network protocol stack. As packets pass through the kernel network protocol stack, hook points are triggered at different stages, and the rule intercepts packets at the corresponding hook points. For example, the INPUT chain processes packets entering the local device, and the OUTPUT chain processes packets sent from the local device. |
| [OH_TrafficFilter_CaptureDirection](#oh_trafficfilter_capturedirection) | OH_TrafficFilter_CaptureDirection | Indicates the direction in which packets are captured in bypass mode. This parameter specifies whether to capture incoming, outgoing, or bidirectional packets in a packet capture session. |
| [OH_TrafficFilter_PacketDecision](#oh_trafficfilter_packetdecision) | OH_TrafficFilter_PacketDecision | Enumerates the packet processing decision types. |
| [OH_TrafficFilter_PacketCopyMode](#oh_trafficfilter_packetcopymode) | OH_TrafficFilter_PacketCopyMode | Enumerates the packet copy modes. |

### Macros

| Name | Description |
| -- | -- |
| OH_TRAFFICFILTER_IP_ADDRLEN       16 | Maximum length of the IP address byte array (compatible with both IPv4 and IPv6).<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MAX_MULTI_IP_COUNT  16 | Maximum number of IP addresses supported for multi–IP address matching.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MAX_MULTI_PORT_COUNT 64 | Maximum number of ports supported for multi-port matching.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_COPY_META   0 | NFQueue packet copy mode: copies only metadata.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_COPY_PACKET 0xFFFF | NFQueue packet copy mode: copies the entire packet.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_DEFAULT_COPY_LEN    0xFFFF | Default length of the copied NFQueue packet, in bytes. If the value is **0xFFFF**, the entire packet is copied; if a smaller value, such as **128**, is used, only the packet header is copied.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_DEFAULT_QUEUE_MAXLEN  1024 | Default maximum length of the NFQueue queue (number of packets).<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_FLAG_FAIL_OPEN  0x1 | NFQueue queue flag: FAIL-OPEN mode. When a user-mode process crashes, the kernel automatically allows packets to pass to avoid network interruption.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MAC_ADDRSTRLEN       18 | Maximum length of a MAC address string (in the XX:XX:XX:XX:XX:XX format).<br>**Since**: 26.0.1 |
| OH_TRAFFICFILTER_MIN_PRIORITY        1 | Minimum priority.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MAX_PRIORITY        10000 | Maximum priority.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MIN_GROUP_ID        1 | Minimum group ID value.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_MAX_GROUP_ID        65535 | Maximum group ID value.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_IFNAMSIZ            32 | Maximum length of the network interface name.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ANY           0 | Protocol constant: any protocol.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_PROTO_TCP           6 | Protocol constant: TCP.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_PROTO_UDP           17 | Protocol constant: UDP.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ICMP          1 | Protocol constant: ICMP.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ICMPV6        58 | Protocol constant: ICMPv6.<br>**Since**: 26.0.0 |
| OH_TRAFFICFILTER_CAPTURE_SESSION_MAX      5 | Maximum number of capture sessions globally.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_USER_SESSION_MAX 2 | Maximum number of capture sessions per user.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MAX_SNAPLEN      65535 | Maximum capture length (snaplen) in bytes. 0 means no truncation.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_SNAPLEN  1500 | Default capture length (snaplen) in bytes.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_RINGBUF_SIZE   (2 \* 1024 \* 1024) | Default ring buffer capacity in bytes.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MIN_RINGBUF_SIZE      (1 \* 1024 \* 1024) | Minimum ring buffer capacity in bytes.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MAX_RINGBUF_SIZE      (16 \* 1024 \* 1024) | Maximum ring buffer capacity in bytes.<br>**Since**: 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_TIMEOUT_SEC   600 | Default capture session timeout in seconds. The system reclaims the session when no consumer activity is observed within this window (for example, the capturing application exited silently).<br>**Since**: 26.1.0 |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef OH_TrafficFilter_PacketDecision (\*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc\* packet, void\* userData)](#oh_trafficfilter_packetcallback) | OH_TrafficFilter_PacketCallback | Packet callback function type |
| [typedef void (\*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord \*record, void \*userData)](#oh_trafficfilter_capturecallback) | OH_TrafficFilter_CaptureCallback | Callback function type of packet capture records. This interface is invoked each time a packet capture record is obtained from the ring buffer. It needs to be registered through [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback). |

## Enum type description

### OH_TrafficFilter_ErrCode

```c
enum OH_TrafficFilter_ErrCode
```

**Description**

Defines the error codes for traffic filtering and redirection.

<!--Device-enum OH_TrafficFilter_ErrCode--><!--Device-enum OH_TrafficFilter_ErrCode-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_OK = 0 | Operation succeeded.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_OK = 0--><!--Device-OH_TRAFFICFILTER_OK = 0-End--> |
| OH_TRAFFICFILTER_E_BASE = 29410000 | Base value for the error code.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_E_BASE = 29410000--><!--Device-OH_TRAFFICFILTER_E_BASE = 29410000-End--> |
| OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201 | Permission denied.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201--><!--Device-OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201-End--> |
| OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101) | Parameter error (invalid priority, IP address, port, or group ID).<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101)--><!--Device-OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101)-End--> |
| OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102) | Resource not found (rule, target, process, or group ID not found).<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102)--><!--Device-OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102)-End--> |
| OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103) | Too many rules.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103)--><!--Device-OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103)-End--> |
| OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104) | Group ID already in use.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104)--><!--Device-OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104)-End--> |
| OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105) | NFQueue error (initialization failed or no available queue).<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105)--><!--Device-OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105)-End--> |
| OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106) | The UDP redirection in TPROXY mode fails. Scenarios include transparent socket creation failure, TPR proxy resource exhaustion, policy-based routing or rule delivery failure, service unavailability, or IPC invoking failure.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106)--><!--Device-OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106)-End--> |
| OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107) | The number of global packet capture sessions has reached the upper limit(five) of the system or the upper limit(two) of packet capture sessions of a single application UID.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107)--><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107)-End--> |
| OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108) | An internal error occurs in the packet capture service. This parameter is returned when the packet capture service is unavailable, the IPC fails to be invoked, or the packet capture resource fails to be allocated.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108)--><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108)-End--> |

### OH_TrafficFilter_IPMatchType

```c
enum OH_TrafficFilter_IPMatchType
```

**Description**

Defines an IP match type.

<!--Device-enum OH_TrafficFilter_IPMatchType--><!--Device-enum OH_TrafficFilter_IPMatchType-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_IP_MATCH_ANY = 0 | Any IP address.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_ANY = 0--><!--Device-OH_TRAFFICFILTER_IP_MATCH_ANY = 0-End--> |
| OH_TRAFFICFILTER_IP_MATCH_SINGLE | Single IP address.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_SINGLE--><!--Device-OH_TRAFFICFILTER_IP_MATCH_SINGLE-End--> |
| OH_TRAFFICFILTER_IP_MATCH_CIDR | CIDR (for example, **192.168.1.0/24**, which matches all IP addresses in the subnet).<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_CIDR--><!--Device-OH_TRAFFICFILTER_IP_MATCH_CIDR-End--> |
| OH_TRAFFICFILTER_IP_MATCH_RANGE | IP address range.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_RANGE--><!--Device-OH_TRAFFICFILTER_IP_MATCH_RANGE-End--> |
| OH_TRAFFICFILTER_IP_MATCH_MULTI | Multiple IP addresses.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_MULTI--><!--Device-OH_TRAFFICFILTER_IP_MATCH_MULTI-End--> |

### OH_TrafficFilter_IPFamily

```c
enum OH_TrafficFilter_IPFamily
```

**Description**

Defines an IP address family.

<!--Device-enum OH_TrafficFilter_IPFamily--><!--Device-enum OH_TrafficFilter_IPFamily-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0 | Unspecified IP address family.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0-End--> |
| OH_TRAFFICFILTER_IP_FAMILY_V4 = 1 | IPv4 address family.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V4 = 1--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V4 = 1-End--> |
| OH_TRAFFICFILTER_IP_FAMILY_V6 = 2 | IPv6 address family.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V6 = 2--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V6 = 2-End--> |

### OH_TrafficFilter_PortMatchType

```c
enum OH_TrafficFilter_PortMatchType
```

**Description**

Defines a port match type.

<!--Device-enum OH_TrafficFilter_PortMatchType--><!--Device-enum OH_TrafficFilter_PortMatchType-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_PORT_MATCH_ANY = 0 | Any port.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_ANY = 0--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_ANY = 0-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_SINGLE | Single port.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_SINGLE--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_SINGLE-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_RANGE | Port range.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_RANGE--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_RANGE-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_MULTI | Multiple ports.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_MULTI--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_MULTI-End--> |

### OH_TrafficFilter_HookPoint

```c
enum OH_TrafficFilter_HookPoint
```

**Description**

Enumerates the hook points, specifying where the rule takes effect in the network protocol stack. As packets pass through the kernel network protocol stack, hook points are triggered at different stages, and the rule intercepts packets at the corresponding hook points. For example, the INPUT chain processes packets entering the local device, and the OUTPUT chain processes packets sent from the local device.

<!--Device-enum OH_TrafficFilter_HookPoint--><!--Device-enum OH_TrafficFilter_HookPoint-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_HOOK_INPUT = 0 | INPUT chain that processes packets received by the local host.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_INPUT = 0--><!--Device-OH_TRAFFICFILTER_HOOK_INPUT = 0-End--> |
| OH_TRAFFICFILTER_HOOK_OUTPUT | OUTPUT chain that processes packets sent from the local host.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_OUTPUT--><!--Device-OH_TRAFFICFILTER_HOOK_OUTPUT-End--> |
| OH_TRAFFICFILTER_HOOK_FORWARD | FORWARD chain that processes packets forwarded by the local host.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_FORWARD--><!--Device-OH_TRAFFICFILTER_HOOK_FORWARD-End--> |
| OH_TRAFFICFILTER_HOOK_PREROUTING | PREROUTING chain that processes packets that have arrived at the NIC but not been routed.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_PREROUTING--><!--Device-OH_TRAFFICFILTER_HOOK_PREROUTING-End--> |
| OH_TRAFFICFILTER_HOOK_POSTROUTING | POSTROUTING chain that processes packets about to be sent from the NIC.<br>**Since**: 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_POSTROUTING--><!--Device-OH_TRAFFICFILTER_HOOK_POSTROUTING-End--> |

### OH_TrafficFilter_CaptureDirection

```c
enum OH_TrafficFilter_CaptureDirection
```

**Description**

Indicates the direction in which packets are captured in bypass mode. This parameter specifies whether to capture incoming, outgoing, or bidirectional packets in a packet capture session.

<!--Device-enum OH_TrafficFilter_CaptureDirection--><!--Device-enum OH_TrafficFilter_CaptureDirection-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0 | Capture incoming and outgoing packets at the same time.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0-End--> |
| OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1 | Captures only incoming packets.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1-End--> |
| OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2 | Only packets in the direction are captured.<br>**Since**: 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2-End--> |

### OH_TrafficFilter_PacketDecision

```c
enum OH_TrafficFilter_PacketDecision
```

**Description**

Enumerates the packet processing decision types.

<!--Device-enum OH_TrafficFilter_PacketDecision--><!--Device-enum OH_TrafficFilter_PacketDecision-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_DECISION_ACCEPT = 0 | Accepts the packet.<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_DECISION_ACCEPT = 0--><!--Device-OH_TRAFFICFILTER_DECISION_ACCEPT = 0-End--> |
| OH_TRAFFICFILTER_DECISION_DROP | Drops the packet.<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_DECISION_DROP--><!--Device-OH_TRAFFICFILTER_DECISION_DROP-End--> |

### OH_TrafficFilter_PacketCopyMode

```c
enum OH_TrafficFilter_PacketCopyMode
```

**Description**

Enumerates the packet copy modes.

<!--Device-enum OH_TrafficFilter_PacketCopyMode--><!--Device-enum OH_TrafficFilter_PacketCopyMode-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_TRAFFICFILTER_COPY_MODE_META = 0 | Copies only the metadata (without copying the packet data).<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_META = 0--><!--Device-OH_TRAFFICFILTER_COPY_MODE_META = 0-End--> |
| OH_TRAFFICFILTER_COPY_MODE_HEADER = 1 | Copies only the packet header (specified by **packetCopyLen**).<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_HEADER = 1--><!--Device-OH_TRAFFICFILTER_COPY_MODE_HEADER = 1-End--> |
| OH_TRAFFICFILTER_COPY_MODE_FULL = 2 | Copies the entire packet.<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_FULL = 2--><!--Device-OH_TRAFFICFILTER_COPY_MODE_FULL = 2-End--> |
| OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3 | Copies the packet of the specified maximum length.<br>**Since**: 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3--><!--Device-OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3-End--> |


## Function description

### OH_TrafficFilter_PacketCallback()

```c
typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)
```

**Description**

Packet callback function type

<!--Device-typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)--><!--Device-typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_TrafficFilter_PacketDesc](capi-trafficfilter-oh-trafficfilter-packetdesc.md)\* packet | Packet descriptor |
| void\* userData | User data |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_TrafficFilter_PacketDecision](capi-net-trafficfilter-type-h.md#oh_trafficfilter_packetdecision) | Packet decision (ACCEPT or DROP) |

### OH_TrafficFilter_CaptureCallback()

```c
typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)
```

**Description**

Callback function type of packet capture records. This interface is invoked each time a packet capture record is obtained from the ring buffer. It needs to be registered through [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback).

<!--Device-typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)--><!--Device-typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)-End-->

**System capability**: SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_TrafficFilter_CaptureRecord](capi-trafficfilter-oh-trafficfilter-capturerecord.md) \*record | [in] Packet capture records. Valid only during the current callback call. |
| void \*userData | [in] User data, that is, the value transferred during registration callback. |


