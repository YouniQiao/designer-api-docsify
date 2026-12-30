# net_trafficfilter.h

## 概述

声明网络流量过滤与重定向功能的C接口。该头文件提供创建和销毁报文控制器、注册报文回调、添加和清除过滤规则，以及创建和销毁流量重定向器、添加和清除重定向规则的接口。 <br>适用于需要在系统层面对网络数据包进行拦截、过滤和重定向的应用场景。

**库：** libnet_trafficfilter.so

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector\*\* redirector)](#oh_trafficfilter_createredirector) | 创建流量重定向实例，用于将TCP流量重定向到代理服务器。 资源管理：必须调用[OH_TrafficFilter_DestroyRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector)释放资源。 如果该函数失败，不会返回有效的重定向器。 |
| [int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector\* redirector)](#oh_trafficfilter_destroyredirector) | 销毁重定向实例并释放相关资源（包括规则），调用后句柄将失效。 |
| [int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector\* redirector, const OH_TrafficFilter_RedirectRule\* rule)](#oh_trafficfilter_addredirectrule) | 添加TCP流量重定向规则，将匹配的流量重定向到指定的代理服务器。 如需清除重定向规则，需要调用[OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule)。 |
| [int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector\* redirector)](#oh_trafficfilter_clearredirectrule) | 清除所有重定向规则。 |
| [int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector\* redirector, const OH_TrafficFilter_UdpTproxyRule\* rule)](#oh_trafficfilter_addudptproxyrule) | 添加一条UDP TPROXY重定向规则，将匹配的UDP报文透明重定向到 重定向实例的本地监听Socket。 规则添加成功后，可通过[OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd)获取透明监听Socket 的文件描述符并接收重定向报文。 删除规则请调用[OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule)。 |
| [int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector\* redirector, int32_t\* fd)](#oh_trafficfilter_gettproxyfd) | 获取重定向实例的UDP透明监听Socket文件描述符。 透明监听Socket在第一条UDP重定向规则添加成功后创建。 返回的fd是重定向实例透明Socket的副本，由调用方持有； 不再需要时，调用方必须调用close()关闭该fd。 销毁重定向实例时，仅关闭该实例持有的Socket，不会关闭本接口返回的fd副本。 返回的fd可通过recvmsg()接收重定向的UDP报文，报文原始目的地址通过IP_ORIGDSTADDR或 IPV6_ORIGDSTADDR辅助控制消息获取。 |
| [int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo\* connection_info, OH_TrafficFilter_ProcessInfo\* process_info)](#oh_trafficfilter_queryprocess) | 根据网络连接信息查询对应的进程信息。 通过源IP、目的IP、源端口、目的端口和协议类型组成的五元组连接信息，查询发起该连接的进程信息。 |
| [int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController\* controller, const OH_TrafficFilter_FilterRule\* rule)](#oh_trafficfilter_addpacketrule) | 设置报文过滤规则 向控制器链添加报文过滤规则。 仅匹配规则的报文会被拦截并发送到回调函数。 |
| [int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_clearpacketrule) | 清除控制器中的所有报文过滤规则。 |
| [int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config\* config, OH_TrafficFilter_PacketController\*\* controller)](#oh_trafficfilter_createpacketcontroller) | 创建报文控制器实例。 创建用于拦截和过滤网络报文的报文控制器。 资源管理：该实例占用系统资源。 必须调用[OH_TrafficFilter_DestroyPacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller)释放资源。 如果该函数失败，不会返回有效的控制器。 |
| [int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_destroypacketcontroller) | 销毁报文控制器实例。 销毁控制器并释放相关资源，包括规则和回调。 调用此函数后，句柄将失效，请勿再次使用。 |
| [int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController\* controller, OH_TrafficFilter_PacketCallback callback, void\* userData)](#oh_trafficfilter_registerpacketcallback) | 注册报文回调函数。 注册回调函数以处理拦截的报文。 当报文匹配过滤规则时，将触发该回调。 |
| [int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController\* controller)](#oh_trafficfilter_unregisterpacketcallback) | 注销当前的报文回调函数。 调用此函数后，将不再向回调传递报文。 |
| [int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig \*config, OH_TrafficFilter_CaptureSession \*\*session)](#oh_trafficfilter_createcapturesession) | 创建旁路抓包会话，用于将匹配过滤条件的报文副本发送到应用进程。 旁路抓包会话由一个过滤规则和一个独立的内核环形缓冲区组成，用于在不影响原始报文转发的前提下， 将匹配过滤条件的报文副本发送到应用进程。会话创建后，过滤规则和环形缓冲区由系统创建， 环形缓冲区的文件描述符由系统内部持有和使用，不向调用者提供；抓包记录通过 [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调发送。<br> 资源管理：每个会话占用一个系统环形缓冲区槽位，当前版本系统全局最多支持5个会话， 单个应用UID（调用方UID）最多支持2个并发会话。必须调用[OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) 释放资源，会话不会自动过期，在被销毁前一直占用其槽位；应用进程退出后由系统回收。 如果该函数失败，不会返回有效的会话。 |
| [int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession \*session, const OH_TrafficFilter_CaptureConfig \*config)](#oh_trafficfilter_updatecaptureconfig) | 更新抓包会话的过滤规则。 可更新会话的UID、抓包方向、协议、每个报文最多抓取的字节数、源/目的IP、端口范围和接口索引等过滤条件。 会话处于启动状态时不能更新，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。 抓包会话创建后不支持修改pcapHeader配置，如果新配置的pcapHeader值与创建会话时不一致 （一方为0、另一方非0），该函数返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 |
| [int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession \*session, OH_TrafficFilter_CaptureCallback callback, void \*userData)](#oh_trafficfilter_registercapturecallback) | 注册抓包记录回调，每次从环形缓冲区取到一条抓包记录时触发该回调。 该函数在系统内部设置会话的回调状态，必须在调用[OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture)之前完成。 重复调用该函数会替换已有回调。会话处于启动状态时不能更换回调，需先调用 [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。 |
| [int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_unregistercapturecallback) | 注销抓包记录回调。 注销由[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调，调用后不再向回调发送抓包记录 （未发送的本地积压记录已在停止抓包时丢弃）。该函数会等待正在执行的回调返回（超时上限为3s）， 回调不得无限阻塞或在执行期间释放userData；该函数返回后不再以该userData调用回调。 会话处于启动状态时不能注销回调，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。 |
| [int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_startcapture) | 启动抓包会话，开始从内核环形缓冲区读取抓包记录并通过回调发送。 启动后，持续从内核环形缓冲区读取抓包记录，并通过已注册的回调发送。 启动前必须已通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册回调，否则返回 [OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。已停止的会话可再次启动。 |
| [int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_stopcapture) | 停止抓包会话。 停止后不再向回调发送抓包记录，未发送的本地积压记录被丢弃。停止已停止的会话会成功且不执行任何操作。 |
| [int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession \*session)](#oh_trafficfilter_destroycapturesession) | 销毁抓包会话，删除过滤规则并释放系统环形缓冲区槽位。 销毁会话时删除过滤规则、释放系统环形缓冲区槽位，并关闭会话的环形缓冲区文件描述符。 调用后句柄失效，不可再使用。该函数会等待正在执行的回调返回（超时上限为3s）。 会话处于启动状态时不能销毁，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。 |

## 函数说明

### OH_TrafficFilter_CreateRedirector()

```c
int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)
```

**描述：**

创建流量重定向实例，用于将TCP流量重定向到代理服务器。 资源管理：必须调用[OH_TrafficFilter_DestroyRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector)释放资源。 如果该函数失败，不会返回有效的重定向器。

<!--Device-int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)--><!--Device-int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.0

**资源释放：** [OH_TrafficFilter_DestroyRedirector()](#oh_trafficfilter_destroyredirector)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t group_id | 重定向链标识符。这是应用内的逻辑分组ID。同一应用内的多个重定向器可以使用不同的group_id。 不同应用的相同group_id会自动隔离。有效范围为[[OH_TRAFFICFILTER_MIN_GROUP_ID](capi-net-trafficfilter-type-h.md#宏定义), [OH_TRAFFICFILTER_MAX_GROUP_ID](capi-net-trafficfilter-type-h.md#宏定义)]，包含两个边界。 如果group_id超出此范围，该函数返回 [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 |
| uint32_t priority | 优先级。决定不同group_id链之间的执行顺序，数值越小越先执行。 注意：重定向器优先级高于报文过滤器优先级。 有效范围为[[OH_TRAFFICFILTER_MIN_PRIORITY](capi-net-trafficfilter-type-h.md#宏定义), [OH_TRAFFICFILTER_MAX_PRIORITY](capi-net-trafficfilter-type-h.md#宏定义)]，包含两个边界。 如果priority超出此范围，该函数返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\*\* redirector | 出参，成功时为重定向句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。<br>[OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - group_id已存在。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 参数错误。 |

### OH_TrafficFilter_DestroyRedirector()

```c
int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)
```

**描述：**

销毁重定向实例并释放相关资源（包括规则），调用后句柄将失效。

<!--Device-int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)--><!--Device-int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | OH_TrafficFilter_Redirector句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - redirector为NULL。<br>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的重定向器句柄。 |

### OH_TrafficFilter_AddRedirectRule()

```c
int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)
```

**描述：**

添加TCP流量重定向规则，将匹配的流量重定向到指定的代理服务器。 如需清除重定向规则，需要调用[OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule)。

<!--Device-int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | OH_TrafficFilter_Redirector句柄。 |
| [const OH_TrafficFilter_RedirectRule](capi-trafficfilter-oh-trafficfilter-redirectrule.md)\* rule | 重定向规则。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - redirector或rule为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 规则数量过多。</li></ul> |

### OH_TrafficFilter_ClearRedirectRule()

```c
int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)
```

**描述：**

清除所有重定向规则。

<!--Device-int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)--><!--Device-int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | OH_TrafficFilter_Redirector句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - redirector为NULL。 |

### OH_TrafficFilter_AddUdpTproxyRule()

```c
int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)
```

**描述：**

添加一条UDP TPROXY重定向规则，将匹配的UDP报文透明重定向到 重定向实例的本地监听Socket。 规则添加成功后，可通过[OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd)获取透明监听Socket 的文件描述符并接收重定向报文。 删除规则请调用[OH_TrafficFilter_ClearRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule)。

<!--Device-int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddUdpTproxyRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_UdpTproxyRule* rule)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | [in] OH_TrafficFilter_Redirector句柄。不能为NULL。 |
| [const OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md)\* rule | [in] UDP TPROXY重定向规则，由[OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md)描述。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - redirector或rule为NULL，或规则参数不合法。<br>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 规则数量超过上限。<br>[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - TPROXY资源分配或规则下发失败，或服务不可用。 |

### OH_TrafficFilter_GetTproxyFd()

```c
int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)
```

**描述：**

获取重定向实例的UDP透明监听Socket文件描述符。 透明监听Socket在第一条UDP重定向规则添加成功后创建。 返回的fd是重定向实例透明Socket的副本，由调用方持有； 不再需要时，调用方必须调用close()关闭该fd。 销毁重定向实例时，仅关闭该实例持有的Socket，不会关闭本接口返回的fd副本。 返回的fd可通过recvmsg()接收重定向的UDP报文，报文原始目的地址通过IP_ORIGDSTADDR或 IPV6_ORIGDSTADDR辅助控制消息获取。

<!--Device-int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)--><!--Device-int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector* redirector, int32_t* fd)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)\* redirector | [in] OH_TrafficFilter_Redirector句柄。不能为NULL。 |
| int32_t\* fd | [out] 出参，成功时为UDP透明监听Socket文件描述符，失败时为-1。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限，或重定向实例不属于调用方。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - redirector或fd为NULL。<br>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到重定向实例句柄。<br>[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未添加UDP重定向规则、复制透明Socket文件描述符失败或服务不可用。 |

### OH_TrafficFilter_QueryProcess()

```c
int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)
```

**描述：**

根据网络连接信息查询对应的进程信息。 通过源IP、目的IP、源端口、目的端口和协议类型组成的五元组连接信息，查询发起该连接的进程信息。

<!--Device-int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)--><!--Device-int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_TrafficFilter_ConnectionInfo](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)\* connection_info | 输入的连接信息。 |
| [OH_TrafficFilter_ProcessInfo](capi-trafficfilter-oh-trafficfilter-processinfo.md)\* process_info | 输出的进程信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。<br>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。<br>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 输入参数无效。<br>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到进程。 |

### OH_TrafficFilter_AddPacketRule()

```c
int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)
```

**描述：**

设置报文过滤规则 向控制器链添加报文过滤规则。 仅匹配规则的报文会被拦截并发送到回调函数。

<!--Device-int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)--><!--Device-int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] OH_TrafficFilter_PacketController句柄。 |
| [const OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md)\* rule | [in] 过滤规则。不能为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - controller或rule为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 规则数量过多。</li></ul> |

### OH_TrafficFilter_ClearPacketRule()

```c
int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)
```

**描述：**

清除控制器中的所有报文过滤规则。

<!--Device-int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] OH_TrafficFilter_PacketController句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - controller为NULL。</li></ul> |

### OH_TrafficFilter_CreatePacketController()

```c
int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)
```

**描述：**

创建报文控制器实例。 创建用于拦截和过滤网络报文的报文控制器。 资源管理：该实例占用系统资源。 必须调用[OH_TrafficFilter_DestroyPacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller)释放资源。 如果该函数失败，不会返回有效的控制器。

<!--Device-int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)--><!--Device-int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**资源释放：** [OH_TrafficFilter_DestroyPacketController()](#oh_trafficfilter_destroypacketcontroller)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| uint32_t groupId | [in] 过滤链标识符。 这是应用内的逻辑分组ID。 同一应用内的多个控制器可以使用不同的groupId。 不同应用的相同groupId会自动隔离。 |
| uint32_t priority | [in] 优先级（决定不同groupId链之间的执行顺序，数值越小越先执行）。 |
| [const OH_TrafficFilter_Config](capi-trafficfilter-oh-trafficfilter-config.md)\* config | [in] 配置参数（可以为NULL以使用默认配置）。 |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\*\* controller | [out] 出参，<ul><li>成功时为报文控制器句柄。</li></ul> |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - groupId已存在。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - priority无效。</li> <li>[OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - NFQueue初始化失败。</li></ul> |

### OH_TrafficFilter_DestroyPacketController()

```c
int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)
```

**描述：**

销毁报文控制器实例。 销毁控制器并释放相关资源，包括规则和回调。 调用此函数后，句柄将失效，请勿再次使用。

<!--Device-int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] OH_TrafficFilter_PacketController句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - controller为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的控制器句柄。</li></ul> |

### OH_TrafficFilter_RegisterPacketCallback()

```c
int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)
```

**描述：**

注册报文回调函数。 注册回调函数以处理拦截的报文。 当报文匹配过滤规则时，将触发该回调。

<!--Device-int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)--><!--Device-int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] OH_TrafficFilter_PacketController句柄。不能为NULL。 |
| [OH_TrafficFilter_PacketCallback](capi-net-trafficfilter-type-h.md#oh_trafficfilter_packetcallback) callback | [in] 回调函数指针。不能为NULL。 |
| void\* userData | [in] 用户数据（将在回调中传回）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - controller或callback为NULL。</li></ul> |

### OH_TrafficFilter_UnregisterPacketCallback()

```c
int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)
```

**描述：**

注销当前的报文回调函数。 调用此函数后，将不再向回调传递报文。

<!--Device-int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)--><!--Device-int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)\* controller | [in] OH_TrafficFilter_PacketController句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - controller为NULL。</li></ul> |

### OH_TrafficFilter_CreateCaptureSession()

```c
int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)
```

**描述：**

创建旁路抓包会话，用于将匹配过滤条件的报文副本发送到应用进程。 旁路抓包会话由一个过滤规则和一个独立的内核环形缓冲区组成，用于在不影响原始报文转发的前提下， 将匹配过滤条件的报文副本发送到应用进程。会话创建后，过滤规则和环形缓冲区由系统创建， 环形缓冲区的文件描述符由系统内部持有和使用，不向调用者提供；抓包记录通过 [OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调发送。<br> 资源管理：每个会话占用一个系统环形缓冲区槽位，当前版本系统全局最多支持5个会话， 单个应用UID（调用方UID）最多支持2个并发会话。必须调用[OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession) 释放资源，会话不会自动过期，在被销毁前一直占用其槽位；应用进程退出后由系统回收。 如果该函数失败，不会返回有效的会话。

<!--Device-int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)--><!--Device-int32_t OH_TrafficFilter_CreateCaptureSession(const OH_TrafficFilter_CaptureConfig *config, OH_TrafficFilter_CaptureSession **session)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**资源释放：** [OH_TrafficFilter_DestroyCaptureSession()](#oh_trafficfilter_destroycapturesession)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) \*config | [in] 抓包配置参数。不能为NULL。使用前须通过memset清零并设置size字段。 |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*\*session | [out] 出参，成功时为抓包会话句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - config或session为NULL，或config字段无效（例如非法的抓包方向或协议取值、源IP与目的IP的地址族不一致、ICMP/ICMPV6协议下配置了端口过滤、网卡索引[0, 65535]）。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 已达到系统全局会话上限（5个）或单个应用UID会话上限（2个）。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 抓包服务内部错误（服务不可用、IPC调用失败或资源分配失败）。</li></ul> |

### OH_TrafficFilter_UpdateCaptureConfig()

```c
int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)
```

**描述：**

更新抓包会话的过滤规则。 可更新会话的UID、抓包方向、协议、每个报文最多抓取的字节数、源/目的IP、端口范围和接口索引等过滤条件。 会话处于启动状态时不能更新，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。 抓包会话创建后不支持修改pcapHeader配置，如果新配置的pcapHeader值与创建会话时不一致 （一方为0、另一方非0），该函数返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。

<!--Device-int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)--><!--Device-int32_t OH_TrafficFilter_UpdateCaptureConfig(OH_TrafficFilter_CaptureSession *session, const OH_TrafficFilter_CaptureConfig *config)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |
| [const OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) \*config | [in] 新的抓包配置。不能为NULL。使用前须通过memset清零并设置size字段。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session或config为NULL，config字段无效，或pcapHeader值与创建会话时不一致（一方为0、另一方非0）。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话处于启动状态、在抓包回调中调用，或抓包服务内部错误。</li></ul> |

### OH_TrafficFilter_RegisterCaptureCallback()

```c
int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)
```

**描述：**

注册抓包记录回调，每次从环形缓冲区取到一条抓包记录时触发该回调。 该函数在系统内部设置会话的回调状态，必须在调用[OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture)之前完成。 重复调用该函数会替换已有回调。会话处于启动状态时不能更换回调，需先调用 [OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。

<!--Device-int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)--><!--Device-int32_t OH_TrafficFilter_RegisterCaptureCallback(OH_TrafficFilter_CaptureSession *session, OH_TrafficFilter_CaptureCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**资源释放：** [OH_TrafficFilter_UnregisterCaptureCallback()](#oh_trafficfilter_unregistercapturecallback)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |
| [OH_TrafficFilter_CaptureCallback](capi-net-trafficfilter-type-h.md#oh_trafficfilter_capturecallback) callback | [in] 每捕获到一条记录时触发的回调函数，不能为NULL，回调不得无限阻塞 （超时上限为3s，超时将清除当前数据），且上一次回调返回前不会触发下一次回调。 |
| void \*userData | [in] 回传给回调的用户数据。该数据由调用者持有，必须保持有效，直到回调被替换、注销， 或会话销毁且对应的正在执行的回调全部结束。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功，已有回调会被替换。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session或callback为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话处于启动状态、在抓包回调中调用，或抓包服务内部错误。</li></ul> |

### OH_TrafficFilter_UnregisterCaptureCallback()

```c
int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)
```

**描述：**

注销抓包记录回调。 注销由[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调，调用后不再向回调发送抓包记录 （未发送的本地积压记录已在停止抓包时丢弃）。该函数会等待正在执行的回调返回（超时上限为3s）， 回调不得无限阻塞或在执行期间释放userData；该函数返回后不再以该userData调用回调。 会话处于启动状态时不能注销回调，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。

<!--Device-int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_UnregisterCaptureCallback(OH_TrafficFilter_CaptureSession *session)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话处于启动状态、在抓包回调中调用，或抓包服务内部错误。</li></ul> |

### OH_TrafficFilter_StartCapture()

```c
int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)
```

**描述：**

启动抓包会话，开始从内核环形缓冲区读取抓包记录并通过回调发送。 启动后，持续从内核环形缓冲区读取抓包记录，并通过已注册的回调发送。 启动前必须已通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册回调，否则返回 [OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。已停止的会话可再次启动。

<!--Device-int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_StartCapture(OH_TrafficFilter_CaptureSession *session)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话未注册回调、会话已启动、在抓包回调中调用，或抓包服务内部错误。</li></ul> |

### OH_TrafficFilter_StopCapture()

```c
int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)
```

**描述：**

停止抓包会话。 停止后不再向回调发送抓包记录，未发送的本地积压记录被丢弃。停止已停止的会话会成功且不执行任何操作。

<!--Device-int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_StopCapture(OH_TrafficFilter_CaptureSession *session)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。停止已停止的会话也会成功且不执行任何操作。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话从未启动、在抓包回调中调用，或抓包服务内部错误。</li></ul> |

### OH_TrafficFilter_DestroyCaptureSession()

```c
int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)
```

**描述：**

销毁抓包会话，删除过滤规则并释放系统环形缓冲区槽位。 销毁会话时删除过滤规则、释放系统环形缓冲区槽位，并关闭会话的环形缓冲区文件描述符。 调用后句柄失效，不可再使用。该函数会等待正在执行的回调返回（超时上限为3s）。 会话处于启动状态时不能销毁，需先调用[OH_TrafficFilter_StopCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_stopcapture)停止抓包。

<!--Device-int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)--><!--Device-int32_t OH_TrafficFilter_DestroyCaptureSession(OH_TrafficFilter_CaptureSession *session)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**需要权限：** ohos.permission.kernel.TRAFFIC_FILTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) \*session | [in] 抓包会话句柄，通过[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)创建。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | <ul><li>[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 成功。</li> <li>[OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 缺少权限。</li> <li>[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - session为NULL。</li> <li>[OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 未找到指定的会话句柄。</li> <li>[OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - 会话处于启动状态、在抓包回调中调用，或抓包服务内部错误。</li></ul> |


