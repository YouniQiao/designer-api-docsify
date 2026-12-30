# oh_data_values_buckets.h

## 概述

提供与存储数据值相关的结构定义、函数和枚举。

**引用文件：** database/data/oh_data_values_buckets.h

**库：** libnative_rdb_ndk.z.so

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**相关模块：** [RDB](capi-arkdata-rdb.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) | OH_Data_VBuckets | 定义OH_Data_VBuckets结构体类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Data_VBuckets \*OH_VBuckets_Create(void)](#oh_vbuckets_create) | 创建OH_Data_VBuckets实例。 |
| [int OH_VBuckets_Destroy(OH_Data_VBuckets \*buckets)](#oh_vbuckets_destroy) | 销毁OH_Data_VBuckets对象。<br> 本接口仅销毁OH_Data_VBuckets对象本身，不会销毁已通过OH_VBuckets_PutRow或OH_VBuckets_PutRows 添加的各行，各行须由调用者自行销毁。 |
| [int OH_VBuckets_PutRow(OH_Data_VBuckets \*buckets, const OH_VBucket \*row)](#oh_vbuckets_putrow) | 添加OH_VBucket类型数据。<br> 本接口仅将row的指针添加到OH_Data_VBuckets对象中，不拷贝row中的数据，也不接管row的所有权。row的 生命周期由调用者管理：row须在所有使用该OH_Data_VBuckets对象的接口（例如OH_Rdb_BatchInsert） 执行完成前保持有效，之后才可通过row的destroy方法销毁。若row提前被销毁，OH_Data_VBuckets将持有 悬垂指针，后续接口对其解引用属于未定义行为（use-after-free），可能崩溃或产生不可预期结果。 |
| [int OH_VBuckets_PutRows(OH_Data_VBuckets \*buckets, const OH_Data_VBuckets \*rows)](#oh_vbuckets_putrows) | 添加OH_Data_VBuckets类型数据。<br> 与OH_VBuckets_PutRow相同，本接口仅添加rows中各行的指针，不拷贝数据，也不接管所有权。各行须在 相关操作（例如OH_Rdb_BatchInsert）执行完成前保持有效，并由调用者销毁。 |
| [int OH_VBuckets_RowCount(OH_Data_VBuckets \*buckets, size_t \*count)](#oh_vbuckets_rowcount) | 获取OH_Data_VBuckets中OH_VBucket的行数。 |

## 函数说明

### OH_VBuckets_Create()

```c
OH_Data_VBuckets *OH_VBuckets_Create(void)
```

**描述：**

创建OH_Data_VBuckets实例。

<!--Device-OH_Data_VBuckets *OH_VBuckets_Create(void)--><!--Device-OH_Data_VBuckets *OH_VBuckets_Create(void)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Data_VBuckets \*](capi-rdb-oh-data-vbuckets.md) | 执行成功时返回指向OH_Data_VBuckets实例的指针。否则返回NULL。<br>使用完成后，必须通过OH_VBuckets_Destroy接口释放内存。 |

**参考：**

OH_VBuckets_Destroy


### OH_VBuckets_Destroy()

```c
int OH_VBuckets_Destroy(OH_Data_VBuckets *buckets)
```

**描述：**

销毁OH_Data_VBuckets对象。<br> 本接口仅销毁OH_Data_VBuckets对象本身，不会销毁已通过OH_VBuckets_PutRow或OH_VBuckets_PutRows 添加的各行，各行须由调用者自行销毁。

<!--Device-int OH_VBuckets_Destroy(OH_Data_VBuckets *buckets)--><!--Device-int OH_VBuckets_Destroy(OH_Data_VBuckets *buckets)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) \*buckets | 表示指向OH_Data_VBuckets实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_PutRow()

```c
int OH_VBuckets_PutRow(OH_Data_VBuckets *buckets, const OH_VBucket *row)
```

**描述：**

添加OH_VBucket类型数据。<br> 本接口仅将row的指针添加到OH_Data_VBuckets对象中，不拷贝row中的数据，也不接管row的所有权。row的 生命周期由调用者管理：row须在所有使用该OH_Data_VBuckets对象的接口（例如OH_Rdb_BatchInsert） 执行完成前保持有效，之后才可通过row的destroy方法销毁。若row提前被销毁，OH_Data_VBuckets将持有 悬垂指针，后续接口对其解引用属于未定义行为（use-after-free），可能崩溃或产生不可预期结果。

<!--Device-int OH_VBuckets_PutRow(OH_Data_VBuckets *buckets, const OH_VBucket *row)--><!--Device-int OH_VBuckets_PutRow(OH_Data_VBuckets *buckets, const OH_VBucket *row)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) \*buckets | 表示指向OH_Data_VBuckets实例的指针。 |
| [const OH_VBucket](capi-rdb-oh-vbucket.md) \*row | 表示指向OH_VBucket实例的指针，所有权归调用者。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_PutRows()

```c
int OH_VBuckets_PutRows(OH_Data_VBuckets *buckets, const OH_Data_VBuckets *rows)
```

**描述：**

添加OH_Data_VBuckets类型数据。<br> 与OH_VBuckets_PutRow相同，本接口仅添加rows中各行的指针，不拷贝数据，也不接管所有权。各行须在 相关操作（例如OH_Rdb_BatchInsert）执行完成前保持有效，并由调用者销毁。

<!--Device-int OH_VBuckets_PutRows(OH_Data_VBuckets *buckets, const OH_Data_VBuckets *rows)--><!--Device-int OH_VBuckets_PutRows(OH_Data_VBuckets *buckets, const OH_Data_VBuckets *rows)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) \*buckets | 表示指向OH_Data_VBuckets实例的指针。 |
| [const OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) \*rows | 表示指向OH_Data_VBuckets实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_RowCount()

```c
int OH_VBuckets_RowCount(OH_Data_VBuckets *buckets, size_t *count)
```

**描述：**

获取OH_Data_VBuckets中OH_VBucket的行数。

<!--Device-int OH_VBuckets_RowCount(OH_Data_VBuckets *buckets, size_t *count)--><!--Device-int OH_VBuckets_RowCount(OH_Data_VBuckets *buckets, size_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) \*buckets | 表示指向OH_Data_VBuckets实例的指针。 |
| size_t \*count | 一个输出参数，表示OH_Data_VBuckets中OH_VBucket的个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |


