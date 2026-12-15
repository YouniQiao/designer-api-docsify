# NetStack_CertBlob

```c
struct NetStack_CertBlob {...}
```

## 概述

证书数据结构体。

<!--Device-struct NetStack_CertBlob {...}--><!--Device-struct NetStack_CertBlob {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_ssl_c_type.h](capi-net-ssl-c-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| enum [NetStack_CertType](capi-net-ssl-c-type-h.md#netstack_certtype) type | 证书类型。<br><!--Device-enum NetStack_CertType type--><!--Device-enum NetStack_CertType type-End--> |
| uint32_t size | 证书内容长度。<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |
| uint8_t \*data | 证书数据。<br><!--Device-uint8_t *data--><!--Device-uint8_t *data-End--> |


