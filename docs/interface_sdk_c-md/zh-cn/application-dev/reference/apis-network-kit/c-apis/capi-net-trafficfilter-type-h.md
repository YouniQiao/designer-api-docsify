# net_trafficfilter_type.h

## 概述

声明网络流量过滤与重定向功能所需的通用类型和错误码。 该头文件定义了流量过滤与重定向功能中使用的IP地址、端口、接口等匹配条件结构体，报文过滤规则、重定向规则等配置结构体，以及操作返回的错误码。 <br>适用于调用[OH_TrafficFilter_CreateRedirector()](capi-net-trafficfilter-h.md#oh_trafficfilter_createredirector)等接口时构造参数和解析返回值。

**库：** libnet_trafficfilter.so

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](capi-network-kit-trafficfilter.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) | OH_TrafficFilter_IPAddress | 二进制形式的IP地址，支持IPv4和IPv6。 |
| [OH_TrafficFilter_IPCidr](capi-trafficfilter-oh-trafficfilter-ipcidr.md) | OH_TrafficFilter_IPCidr | CIDR（Classless Inter-Domain Routing，无类别域间路由）匹配的IP匹配值。 |
| [OH_TrafficFilter_IPRange](capi-trafficfilter-oh-trafficfilter-iprange.md) | OH_TrafficFilter_IPRange | 范围匹配的IP匹配值。 |
| [OH_TrafficFilter_IPMulti](capi-trafficfilter-oh-trafficfilter-ipmulti.md) | OH_TrafficFilter_IPMulti | 多IP匹配的IP匹配值。 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) | OH_TrafficFilter_IPMatch | IP匹配条件。 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) | OH_TrafficFilter_InterfaceMatch | 接口匹配条件。 |
| [OH_TrafficFilter_PortRange](capi-trafficfilter-oh-trafficfilter-portrange.md) | OH_TrafficFilter_PortRange | 范围匹配的端口匹配值。 |
| [OH_TrafficFilter_PortMulti](capi-trafficfilter-oh-trafficfilter-portmulti.md) | OH_TrafficFilter_PortMulti | 多端口匹配的端口匹配值。 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) | OH_TrafficFilter_PortMatch | 端口匹配条件。 |
| [OH_TrafficFilter_ConnectionInfo](capi-trafficfilter-oh-trafficfilter-connectioninfo.md) | OH_TrafficFilter_ConnectionInfo | 连接信息结构体。 描述一条网络连接的五元组信息（源IP、目的IP、源端口、目的端口、协议类型），用于查询发起该连接的进程信息。 <br>初始化规则：调用[OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess)之前，调用者必须将该结构体清零（例如使用memset）， 然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_ConnectionInfo)。 <br>二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）：系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些字段可以被安全读取。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于当前接口所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 |
| [OH_TrafficFilter_ProcessInfo](capi-trafficfilter-oh-trafficfilter-processinfo.md) | OH_TrafficFilter_ProcessInfo | 进程信息结构体。 存储[OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess)返回的进程信息。<br>初始化规则：调用[OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess)之前， 调用者必须将该结构体清零（例如使用memset），然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小， 通常为sizeof(OH_TrafficFilter_ProcessInfo)。 <br>二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）： 系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些输出字段可以被安全写入。只有被[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)完全覆盖的字段才会被系统写入。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于读取[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)字段本身所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 <br>输出有效性规则：当[OH_TrafficFilter_QueryProcess()](capi-net-trafficfilter-h.md#oh_trafficfilter_queryprocess)返回[OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)时，被[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)覆盖的字段包含有效的输出值。 当接口返回错误时，调用者不应依赖[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)以外的输出字段的值。 |
| [OH_TrafficFilter_UdpTproxyRule](capi-trafficfilter-oh-trafficfilter-udptproxyrule.md) | OH_TrafficFilter_UdpTproxyRule | UDP TPROXY重定向规则。 <br>初始化规则：调用[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)传入本结构体之前， 调用者必须将该结构体清零（例如使用memset）， 然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小， 通常为sizeof(OH_TrafficFilter_UdpTproxyRule)。 <br>二进制兼容规则（ABI，即应用程序二进制接口， 保证新旧版本编译的代码能互相识别结构体布局）： 系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些字段可以被安全读取。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于当前接口所需的最小大小， 接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 后续版本新增的字段在不使用时应保持零初始化。 |
| [OH_TrafficFilter_RedirectRule](capi-trafficfilter-oh-trafficfilter-redirectrule.md) | OH_TrafficFilter_RedirectRule | 流量重定向规则。定义TCP流量重定向规则，将匹配的流量重定向到指定的代理服务器。 <br>初始化规则：调用[OH_TrafficFilter_AddRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule)之前，调用者必须将该结构体清零（例如使用memset）， 然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_RedirectRule)。 <br>二进制兼容规则（ABI，即应用程序二进制接口， 保证新旧版本编译的代码能互相识别结构体布局）：系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些字段可以被安全读取。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于当前接口所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 <br>失败规则：如果[OH_TrafficFilter_AddRedirectRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule)返回错误，不保证规则已被添加或生效。 调用者应在假设规则生效之前检查返回值。 |
| [OH_TrafficFilter_PacketDesc](capi-trafficfilter-oh-trafficfilter-packetdesc.md) | OH_TrafficFilter_PacketDesc | 报文描述符。<br> 包含五元组信息和报文数据 |
| [OH_TrafficFilter_Config](capi-trafficfilter-oh-trafficfilter-config.md) | OH_TrafficFilter_Config | NFQueue（Netfilter 框架里的一个“数据包排队通道”）配置结构体。 <br>初始化规则：调用[OH_TrafficFilter_CreatePacketController()](capi-net-trafficfilter-h.md#oh_trafficfilter_createpacketcontroller)之前，调用者必须将该结构体清零（例如使用memset）， 然后将size设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_Config)。 <br>二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）：系统通过size来确定哪些字段可以被安全读取。 如果size小于当前接口所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 如果size大于系统已知的大小，多余的字段将被忽略。 |
| [OH_TrafficFilter_MACMatch](capi-trafficfilter-oh-trafficfilter-macmatch.md) | OH_TrafficFilter_MACMatch | MAC地址匹配条件。 |
| [OH_TrafficFilter_TCPFlagsMatch](capi-trafficfilter-oh-trafficfilter-tcpflagsmatch.md) | OH_TrafficFilter_TCPFlagsMatch | TCP标志位匹配条件。仅对TCP协议有效。 |
| [OH_TrafficFilter_ConntrackMatch](capi-trafficfilter-oh-trafficfilter-conntrackmatch.md) | OH_TrafficFilter_ConntrackMatch | 连接跟踪（Connection Tracking）匹配条件。 |
| [OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md) | OH_TrafficFilter_FilterRule | 报文过滤规则。单个OH_TrafficFilter_FilterRule结构内的条件为逻辑与关系， 添加到同一OH_TrafficFilter_PacketController的多个规则为逻辑或关系。 <br>初始化规则：调用[OH_TrafficFilter_AddPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addpacketrule)之前，调用者必须将该结构体清零（例如使用memset）， 然后将[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_FilterRule)。 <br>二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）： 系统通过[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)来确定哪些字段可以被安全读取。如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)小于当前接口所需的最小大小， 接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果[size](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)大于系统已知的大小，多余的字段将被忽略。 <br>失败规则：如果[OH_TrafficFilter_AddPacketRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addpacketrule)返回错误，不保证规则已被添加或生效。 调用者应先检查返回值，再确认规则是否生效。 |
| [OH_TrafficFilter_CaptureConfig](capi-trafficfilter-oh-trafficfilter-captureconfig.md) | OH_TrafficFilter_CaptureConfig | 抓包会话配置。<br> 一个抓包会话由一个过滤规则和一个独立的内核环形缓冲区组成，过滤规则和环形缓冲区在调用 [OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)时由系统创建，环形缓冲区的文件描述符由系统内部持有和使用， 不向调用者提供。抓包记录通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册的回调递送， 调用[OH_TrafficFilter_StartCapture()](capi-net-trafficfilter-h.md#oh_trafficfilter_startcapture)启动抓包后，由系统内部的消费线程通过回调递送。<br> 过滤条件由UID、抓包方向、协议、源/目的IP（单个IP）和源/目的端口范围组成。ifindex非0时，仅匹配该接口上的报文。 抓包方向与UID由系统在内核中匹配（并按系统用户隔离），其他条件（协议、源/目的IP、源/目的端口范围）在内核中匹配。 抓包可以看到经过内核抓包挂载点的所有报文，包括被防火墙或网络策略阻断的报文。<br> 源/目的IP仅支持单个IPv4或IPv6地址，0.0.0.0或::表示任意IP。当源IP和目的IP均为具体地址时， 两者的地址族必须相同，否则接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。 ICMP/ICMPV6协议不支持端口过滤，配置这两个协议时所有端口字段必须为0，否则接口将返回 [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br> UID选择（抓包范围）： - 抓取所有应用（全量抓包）时，将uid设置为UINT32_MAX。 - 抓取指定应用时，将uid设置为该应用的UID。 - 仅支持单UID过滤，不支持UID范围过滤；uid取其他值时，仅匹配该UID的报文。<br> 初始化规则：调用[OH_TrafficFilter_CreateCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_createcapturesession)之前，调用者必须将该结构体清零（例如使用memset）， 然后将size设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_CaptureConfig)。<br> 二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）： 系统通过size来确定哪些字段可以被安全读取。如果size小于当前接口所需的最小大小， 接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果size大于系统已知的大小，多余的字段将被忽略。 后续版本新增的字段在未使用时应保持零初始化。 |
| [OH_TrafficFilter_CaptureRecord](capi-trafficfilter-oh-trafficfilter-capturerecord.md) | OH_TrafficFilter_CaptureRecord | 抓包记录。 一条记录对应一个被捕获的报文（或其截断部分）。系统使用内部传输头存放UID、方向等过滤元数据，其后为原始IP数据； 系统会剥离内部传输头，并通过该结构体递送记录。 |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md) | OH_TrafficFilter_Redirector | 流量重定向器。 |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) | OH_TrafficFilter_PacketController | 报文控制器。 |
| [OH_TrafficFilter_CaptureSession](capi-trafficfilter-oh-trafficfilter-capturesession.md) | OH_TrafficFilter_CaptureSession | 抓包会话句柄。 该句柄由系统内部管理，调用者不得修改，不得拷贝到其他进程，也不得自行释放。 调用[OH_TrafficFilter_DestroyCaptureSession()](capi-net-trafficfilter-h.md#oh_trafficfilter_destroycapturesession)成功后，句柄失效。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_TrafficFilter_ErrCode](#oh_trafficfilter_errcode) | OH_TrafficFilter_ErrCode | 流量过滤与重定向错误码。 |
| [OH_TrafficFilter_IPMatchType](#oh_trafficfilter_ipmatchtype) | OH_TrafficFilter_IPMatchType | IP匹配类型。 |
| [OH_TrafficFilter_IPFamily](#oh_trafficfilter_ipfamily) | OH_TrafficFilter_IPFamily | IP地址族。 |
| [OH_TrafficFilter_PortMatchType](#oh_trafficfilter_portmatchtype) | OH_TrafficFilter_PortMatchType | 端口匹配类型。 |
| [OH_TrafficFilter_HookPoint](#oh_trafficfilter_hookpoint) | OH_TrafficFilter_HookPoint | 钩子点类型，指定规则在网络协议栈中生效的位置。 报文经过内核网络协议栈时会在不同阶段触发钩子点，规则在对应钩子点处对报文进行拦截。 例如INPUT链处理进入本机的报文，OUTPUT链处理本机发出的报文。 |
| [OH_TrafficFilter_CaptureDirection](#oh_trafficfilter_capturedirection) | OH_TrafficFilter_CaptureDirection | 旁路抓包的抓包方向。 用于指定抓包会话捕获入方向报文、出方向报文或双向报文。 |
| [OH_TrafficFilter_PacketDecision](#oh_trafficfilter_packetdecision) | OH_TrafficFilter_PacketDecision | 报文处理决策类型。 |
| [OH_TrafficFilter_PacketCopyMode](#oh_trafficfilter_packetcopymode) | OH_TrafficFilter_PacketCopyMode | 报文拷贝模式枚举。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_IP_ADDRLEN       16 | IP地址字节数组最大长度（兼容IPv4和IPv6）。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MAX_MULTI_IP_COUNT  16 | 多IP匹配支持的最大IP数量。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MAX_MULTI_PORT_COUNT 64 | 多端口匹配支持的最大端口数量。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_COPY_META   0 | NFQueue报文拷贝模式：仅拷贝元数据。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_COPY_PACKET 0xFFFF | NFQueue报文拷贝模式：拷贝整个报文。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_DEFAULT_COPY_LEN    0xFFFF | 默认NFQueue报文拷贝长度（字节）。设置为0xFFFF表示拷贝整个报文，较小的值（如128）仅拷贝报文头。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_DEFAULT_QUEUE_MAXLEN  1024 | 默认NFQueue最大队列长度（报文数量）。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_NFQUEUE_FLAG_FAIL_OPEN  0x1 | NFQueue队列标志：FAIL-OPEN模式。当用户态进程崩溃时，内核自动放行报文以避免网络中断。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MAC_ADDRSTRLEN       18 | MAC地址字符串最大长度（XX:XX:XX:XX:XX:XX）。<br>**起始版本：** 26.0.1 |
| OH_TRAFFICFILTER_MIN_PRIORITY        1 | 最小优先级值。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MAX_PRIORITY        10000 | 最大优先级值。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MIN_GROUP_ID        1 | 最小Group ID值。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_MAX_GROUP_ID        65535 | 最大Group ID值。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_IFNAMSIZ            32 | 网络接口名称最大长度。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ANY           0 | 协议类型常量：任意协议。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_PROTO_TCP           6 | 协议类型常量：TCP协议。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_PROTO_UDP           17 | 协议类型常量：UDP协议。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ICMP          1 | 协议类型常量：ICMP协议。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_PROTO_ICMPV6        58 | 协议类型常量：ICMPV6协议。<br>**起始版本：** 26.0.0 |
| OH_TRAFFICFILTER_CAPTURE_SESSION_MAX      5 | 全局最大捕获会话数。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_USER_SESSION_MAX 2 | 每个用户的最大捕获会话数。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MAX_SNAPLEN      65535 | 以字节为单位的最大捕获长度(snaplen)。0表示不截断。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_SNAPLEN  1500 | 默认捕获长度（snaplen）以字节为单位。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_RINGBUF_SIZE   (2 \* 1024 \* 1024) | 默认环形缓冲区容量（以字节为单位）。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MIN_RINGBUF_SIZE      (1 \* 1024 \* 1024) | 最小环形缓冲区容量（以字节为单位）。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_MAX_RINGBUF_SIZE      (16 \* 1024 \* 1024) | 最大环形缓冲区容量（以字节为单位）。<br>**起始版本：** 26.1.0 |
| OH_TRAFFICFILTER_CAPTURE_DEFAULT_TIMEOUT_SEC   600 | 默认捕获会话超时（以秒为单位）。 当没有观察到消费者活动时，系统将回收会话 在此窗口内(例如，捕获应用程序退出 悄无声息地)。<br>**起始版本：** 26.1.0 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef OH_TrafficFilter_PacketDecision (\*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc\* packet, void\* userData)](#oh_trafficfilter_packetcallback) | OH_TrafficFilter_PacketCallback | 报文回调函数类型。 |
| [typedef void (\*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord \*record, void \*userData)](#oh_trafficfilter_capturecallback) | OH_TrafficFilter_CaptureCallback | 抓包记录回调函数类型。 每从环形缓冲区取到一条抓包记录时调用，需通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册。 |

## 枚举类型说明

### OH_TrafficFilter_ErrCode

```c
enum OH_TrafficFilter_ErrCode
```

**描述：**

流量过滤与重定向错误码。

<!--Device-enum OH_TrafficFilter_ErrCode--><!--Device-enum OH_TrafficFilter_ErrCode-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_OK = 0 | 操作成功。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_OK = 0--><!--Device-OH_TRAFFICFILTER_OK = 0-End--> |
| OH_TRAFFICFILTER_E_BASE = 29410000 | 错误码基值。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_E_BASE = 29410000--><!--Device-OH_TRAFFICFILTER_E_BASE = 29410000-End--> |
| OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201 | 缺少权限。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201--><!--Device-OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED = 201-End--> |
| OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101) | 参数错误（无效的优先级、IP地址、端口或Group ID）。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101)--><!--Device-OH_TRAFFICFILTER_ERROR_INVALID_PARAM = (OH_TRAFFICFILTER_E_BASE + 101)-End--> |
| OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102) | 资源未找到（规则、目标、进程或Group ID未找到）。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102)--><!--Device-OH_TRAFFICFILTER_ERROR_NOT_FOUND = (OH_TRAFFICFILTER_E_BASE + 102)-End--> |
| OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103) | 规则数量过多。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103)--><!--Device-OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES = (OH_TRAFFICFILTER_E_BASE + 103)-End--> |
| OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104) | Group ID已被占用。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104)--><!--Device-OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE = (OH_TRAFFICFILTER_E_BASE + 104)-End--> |
| OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105) | NFQueue错误（初始化失败或无可用队列）。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105)--><!--Device-OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR = (OH_TRAFFICFILTER_E_BASE + 105)-End--> |
| OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106) | TPROXY方式的UDP重定向失败。 包含透明Socket创建失败、TPROXY资源分配耗尽、策略路由或规则下发失败， 以及服务不可用或IPC调用失败等场景。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106)--><!--Device-OH_TRAFFICFILTER_ERROR_TPROXY_ERROR = (OH_TRAFFICFILTER_E_BASE + 106)-End--> |
| OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107) | 已达到系统全局抓包会话上限（5个）或单个应用UID抓包会话上限（2个）。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107)--><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_SESSION_LIMIT = (OH_TRAFFICFILTER_E_BASE + 107)-End--> |
| OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108) | 抓包服务内部错误。抓包服务不可用、IPC调用失败或抓包资源分配失败时返回。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108)--><!--Device-OH_TRAFFICFILTER_ERROR_CAPTURE_ERROR = (OH_TRAFFICFILTER_E_BASE + 108)-End--> |

### OH_TrafficFilter_IPMatchType

```c
enum OH_TrafficFilter_IPMatchType
```

**描述：**

IP匹配类型。

<!--Device-enum OH_TrafficFilter_IPMatchType--><!--Device-enum OH_TrafficFilter_IPMatchType-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_IP_MATCH_ANY = 0 | 任意IP。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_ANY = 0--><!--Device-OH_TRAFFICFILTER_IP_MATCH_ANY = 0-End--> |
| OH_TRAFFICFILTER_IP_MATCH_SINGLE | 单个IP。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_SINGLE--><!--Device-OH_TRAFFICFILTER_IP_MATCH_SINGLE-End--> |
| OH_TRAFFICFILTER_IP_MATCH_CIDR | CIDR格式（如192.168.1.0/24，表示匹配该子网内的所有IP）。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_CIDR--><!--Device-OH_TRAFFICFILTER_IP_MATCH_CIDR-End--> |
| OH_TRAFFICFILTER_IP_MATCH_RANGE | IP范围。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_RANGE--><!--Device-OH_TRAFFICFILTER_IP_MATCH_RANGE-End--> |
| OH_TRAFFICFILTER_IP_MATCH_MULTI | 多个IP。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_MATCH_MULTI--><!--Device-OH_TRAFFICFILTER_IP_MATCH_MULTI-End--> |

### OH_TrafficFilter_IPFamily

```c
enum OH_TrafficFilter_IPFamily
```

**描述：**

IP地址族。

<!--Device-enum OH_TrafficFilter_IPFamily--><!--Device-enum OH_TrafficFilter_IPFamily-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0 | 未指定的IP地址族。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_UNSPEC = 0-End--> |
| OH_TRAFFICFILTER_IP_FAMILY_V4 = 1 | IPv4地址族。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V4 = 1--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V4 = 1-End--> |
| OH_TRAFFICFILTER_IP_FAMILY_V6 = 2 | IPv6地址族。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V6 = 2--><!--Device-OH_TRAFFICFILTER_IP_FAMILY_V6 = 2-End--> |

### OH_TrafficFilter_PortMatchType

```c
enum OH_TrafficFilter_PortMatchType
```

**描述：**

端口匹配类型。

<!--Device-enum OH_TrafficFilter_PortMatchType--><!--Device-enum OH_TrafficFilter_PortMatchType-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_PORT_MATCH_ANY = 0 | 任意端口。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_ANY = 0--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_ANY = 0-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_SINGLE | 单个端口。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_SINGLE--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_SINGLE-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_RANGE | 端口范围。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_RANGE--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_RANGE-End--> |
| OH_TRAFFICFILTER_PORT_MATCH_MULTI | 多个端口。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_PORT_MATCH_MULTI--><!--Device-OH_TRAFFICFILTER_PORT_MATCH_MULTI-End--> |

### OH_TrafficFilter_HookPoint

```c
enum OH_TrafficFilter_HookPoint
```

**描述：**

钩子点类型，指定规则在网络协议栈中生效的位置。 报文经过内核网络协议栈时会在不同阶段触发钩子点，规则在对应钩子点处对报文进行拦截。 例如INPUT链处理进入本机的报文，OUTPUT链处理本机发出的报文。

<!--Device-enum OH_TrafficFilter_HookPoint--><!--Device-enum OH_TrafficFilter_HookPoint-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_HOOK_INPUT = 0 | INPUT链，处理进入本机的报文。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_INPUT = 0--><!--Device-OH_TRAFFICFILTER_HOOK_INPUT = 0-End--> |
| OH_TRAFFICFILTER_HOOK_OUTPUT | OUTPUT链，处理本机发出的报文。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_OUTPUT--><!--Device-OH_TRAFFICFILTER_HOOK_OUTPUT-End--> |
| OH_TRAFFICFILTER_HOOK_FORWARD | FORWARD链，处理本机转发的报文。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_FORWARD--><!--Device-OH_TRAFFICFILTER_HOOK_FORWARD-End--> |
| OH_TRAFFICFILTER_HOOK_PREROUTING | PREROUTING链，处理刚到达网卡、尚未路由的报文。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_PREROUTING--><!--Device-OH_TRAFFICFILTER_HOOK_PREROUTING-End--> |
| OH_TRAFFICFILTER_HOOK_POSTROUTING | POSTROUTING链，处理即将从网卡发出的报文。<br>**起始版本：** 26.0.0<br><!--Device-OH_TRAFFICFILTER_HOOK_POSTROUTING--><!--Device-OH_TRAFFICFILTER_HOOK_POSTROUTING-End--> |

### OH_TrafficFilter_CaptureDirection

```c
enum OH_TrafficFilter_CaptureDirection
```

**描述：**

旁路抓包的抓包方向。 用于指定抓包会话捕获入方向报文、出方向报文或双向报文。

<!--Device-enum OH_TrafficFilter_CaptureDirection--><!--Device-enum OH_TrafficFilter_CaptureDirection-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0 | 同时抓取入方向和出方向的报文。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_BOTH = 0-End--> |
| OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1 | 仅抓取入方向的报文。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_INGRESS = 1-End--> |
| OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2 | 仅抓取出方向的报文。<br>**起始版本：** 26.1.0<br><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2--><!--Device-OH_TRAFFICFILTER_CAPTURE_DIR_EGRESS = 2-End--> |

### OH_TrafficFilter_PacketDecision

```c
enum OH_TrafficFilter_PacketDecision
```

**描述：**

报文处理决策类型。

<!--Device-enum OH_TrafficFilter_PacketDecision--><!--Device-enum OH_TrafficFilter_PacketDecision-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_DECISION_ACCEPT = 0 | 接收报文。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_DECISION_ACCEPT = 0--><!--Device-OH_TRAFFICFILTER_DECISION_ACCEPT = 0-End--> |
| OH_TRAFFICFILTER_DECISION_DROP | 丢弃报文。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_DECISION_DROP--><!--Device-OH_TRAFFICFILTER_DECISION_DROP-End--> |

### OH_TrafficFilter_PacketCopyMode

```c
enum OH_TrafficFilter_PacketCopyMode
```

**描述：**

报文拷贝模式枚举。

<!--Device-enum OH_TrafficFilter_PacketCopyMode--><!--Device-enum OH_TrafficFilter_PacketCopyMode-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_TRAFFICFILTER_COPY_MODE_META = 0 | 仅拷贝元数据（不拷贝报文数据）。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_META = 0--><!--Device-OH_TRAFFICFILTER_COPY_MODE_META = 0-End--> |
| OH_TRAFFICFILTER_COPY_MODE_HEADER = 1 | 仅拷贝报文头（由packetCopyLen指定）。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_HEADER = 1--><!--Device-OH_TRAFFICFILTER_COPY_MODE_HEADER = 1-End--> |
| OH_TRAFFICFILTER_COPY_MODE_FULL = 2 | 拷贝整个报文。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_FULL = 2--><!--Device-OH_TRAFFICFILTER_COPY_MODE_FULL = 2-End--> |
| OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3 | 按指定最大长度拷贝报文。<br>**起始版本：** 26.0.1<br><!--Device-OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3--><!--Device-OH_TRAFFICFILTER_COPY_MODE_MAXLEN = 3-End--> |


## 函数说明

### OH_TrafficFilter_PacketCallback()

```c
typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)
```

**描述：**

报文回调函数类型。

<!--Device-typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)--><!--Device-typedef OH_TrafficFilter_PacketDecision (*OH_TrafficFilter_PacketCallback)(const OH_TrafficFilter_PacketDesc* packet, void* userData)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_TrafficFilter_PacketDesc](capi-trafficfilter-oh-trafficfilter-packetdesc.md)\* packet | 报文描述符。 |
| void\* userData | 用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_TrafficFilter_PacketDecision](capi-net-trafficfilter-type-h.md#oh_trafficfilter_packetdecision) | 报文决策（接收或丢弃）。 |

### OH_TrafficFilter_CaptureCallback()

```c
typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)
```

**描述：**

抓包记录回调函数类型。 每从环形缓冲区取到一条抓包记录时调用，需通过[OH_TrafficFilter_RegisterCaptureCallback()](capi-net-trafficfilter-h.md#oh_trafficfilter_registercapturecallback)注册。

<!--Device-typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)--><!--Device-typedef void (*OH_TrafficFilter_CaptureCallback)(const OH_TrafficFilter_CaptureRecord *record, void *userData)-End-->

**系统能力：** SystemCapability.Communication.NetManager.NetFirewall

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_TrafficFilter_CaptureRecord](capi-trafficfilter-oh-trafficfilter-capturerecord.md) \*record | [in] 抓包记录。仅在当前回调调用期间有效。 |
| void \*userData | [in] 用户数据，即注册回调时传入的值。 |


